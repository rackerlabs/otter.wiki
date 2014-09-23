We need to figure out how we'll get all the relevant information about load balancers during convergence.

We need to know:

- what load balancers are being managed by the group
- what load balancers may have *previously* been managed by the group
  - (so that if a server goes away after a launch config change we know to delete it from the LB)
- maybe some other stuff



    cyli: I guess here's a question:  what if a user removes a server from a lb and adds it to another lb not associated with a group?  do we fix that?
    cyli: (and how do we fix that?  do we just put it back on the desired lb, without removing it from the other lb?)

---

# Discussion between Glyph and Ying and Manish:

`load_balancers_with_cheese` is probably just all the load balancers for the tenant, or just an optimized list if there are load balancers we know don't matter.  The point is for `converge` to take a complete state of the world.

This is so that converge can check that:

1. the load balancers specified in the launch config indeed still exist (if not, the group should be put into an error state since we cannot scale up again)
2. that all the servers are on the right load balancers already (converge on the desired load balancer state)
3. deleted servers have been removed from the relevant load balancers

## Desired load balancer state of a server
The desired load balancer state for server X means a set of up to 5 load balancer configurations, each configuration containing:

- the ID of the load balancer X's servicenet IP address should be added to
- which port on X should be attached
- what weight it should be added
- whether the server should be moved to draining before being removed from the load balancer, and if so, the maximum amount of time autoscale should wait before forcibly removing it from the load balancer

### Is the desired load balancer state exclusive?

The desired LB state, as defined above, specifies which load balancers the server should be added to.  Does it mean those are the *only* load balancers the server should be added to?

Should the server be removed from all load balancers the tenant has that are not in the desired LB list?

### Where does the desired load balancer state come from?

This depends on whether we want to support only rolling updates (in the AWS/heat sense - replacing all servers that do not conform to the current configuration), or if we wanted to also support non-rolling updates to maintain compatibility with the current behavior (more on this further down).

#### Rolling update case
The desired load balancer state is always specified by the current launch config.  For any particular server:

1. If it is an old server, and out of date:
    - we create a new server that should be added to the new set of load balancers
    - we delete the old server (if it is already active, then we delete it later, after the new server is up)
2. If the server configuration matches the current launch config's server args, we make sure it has been added to the current launch config's load balancers and removed from all other load balancers

#### Non-rolling update case

No matter whether the server is outdated or consistent with the current launch config, we look the desired loadbalancer state on a server by server basis:

- we can get this by storing the desired loadbalancer info in the metadata, and counting that as our source of truth for each server
- we can version launch configs, and store the launch config version as part of the metadata (this would require us to pass all launch configs that may still be relevant to the converge function, though, and for us to keep track of launch config relevancy).

We ensure that each server is indeed attached to all the configured load balancers in its desired load balancer state.

## Scale up/converge on correct state for existing servers

The flow for load balancers work (2, from above) is:

- converge builds, for each server, a mapping of the IDs of the load balancers it is currently on, to the node details (how that server was added to the load balancer, what it's port is, etc.)
- given these mappings and each server's desired load balancer state (more on this later), build a series of load balancer `IStep`s to converge on, for each server

Note that the CLB service will give 422 for some number seconds after an update.  This makes updating many nodes on a single load balancer tedious and slow.

Rather than build a single `IStep` for each node change, converge can group all the adds and deletes for a particular load balancer and then issue a single add call and/or a single delete call to each load balancer.  For instance, instead of separate requests each for:

```
- Add server 1's IP to load balancer 1
- Add server 2's IP to load balancer 1
- Delete server 1's IP from load balancer 3
- Delete server 3's IP from load balancer 3
```

We can do the following 2 requests:

```
- Add server 1 and server 2's IPs to load balancer 1
- Delete server 1 and server 3's IPs from load balancer 3
```

## Deleted servers

Similarly to the 'is the desired load balancer state exclusive' question:

1.  Do we only remove the server from the load balancers in its desired state?
2.  Do we remove the server from all load balancers on the tenant?

Both should be doable if `servers_with_cheese` contains the deleted servers from querying Nova's server details `changes-since` endpoint.  It contains the IP address the server had as well as its metadata.

The argument for removing the deleted server from all load balancers is that the server is gone, and its IP is no longer valid.

@manishtomar brought up a good point in that we have to remove the IP from the load balancers in a timely manner after the server is deleted, else the IP may be reused (possibly after 4 hours or so) and there is a remote possibility that some other server with that same IP is now attached to another load balancer.

## Non-rolling updates

This section is a description of the current behavior of autoscale in how it preserves old/out-of-date servers.

### Current behavior

In the current autoscaling system, if the launch config is updated, only new servers launched after the change will be consistent with the new launch config.  We do not delete the old ones unless there is a scale down event.  There is no automatic replacement of old servers.  

We want to make sure that each server consistently reflects some full launch config though.  For example, if we have launch config A:

    - server configuration A
    - load balancers: 1, 2

And as it's scaling up, the user changes the launch config to B:

    - server configuration B
    - load balancers: 3, 4

We never want a server of configuration A to be attached to load balancers 3 and 4.

This is currently implemented by propagating the launch config in memory all the way through a launch server job.

### Changing behavior to rolling updates only

The current behavior may have been a misfeature, but it's possible that there are people using it to do green/blue deployments.  For example:

- For the first deploy, specify launch config 1, scale up by 5 servers.
- For the second deploy, specify launch config 2, scale up by 5 servers.
- For the third deploy, specify launch config 3, scale down by 5 servers (thus deleting those created by the first deploy) and then scale up by 5 servers.

Before changing to rolling updates only, we'd like to see if there are any users utilizing the system in this way.