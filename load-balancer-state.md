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
2. that all the servers are on the right load balancers already in a single load balancers call.
3. deleted servers have been removed from the relevant load balancers

## Scale up/converge on correct state for existing servers

The flow for load balancers work (2, from above) is:

- converge builds a mapping of which servers are on which load balancers (and what the node ids are) based on each server's IP
- given this mapping and each server's desired load balancer state (more on this later), build a series of `IStep`s
- note that given that the load balancers will give 422 for some seconds after an update, rather than build a single `IStep` for each node change, converge can group all the adds and deletes for a particular load balancer and then issue a single add call and/or a single delete call to each load balancer

### Desired load balancer state of a server
The desired load balancer state for server X means a set of up to 5 load balancer configurations, each configuration containing:

- the ID of the load balancer X's servicenet IP address should be added to
- which port on X should be attached
- what weight it should be added
- whether the server should be moved to draining before being removed from the load balancer, and if so, the maximum amount of time autoscale should wait before forcibly removing it from the load balancer

#### Where does the desired load balancer state come from?

This depends on whether we want to support only rolling updates (in the AWS/heat sense of the word), if we wanted to also support non-rolling updates to maintain compatibility with the current behavior.

Currently, if the launch config is updated, only new servers launched after the change will be consistent with the new launch config.  We do not delete the old ones unless there is a scale down event.  There is no automatic replacement of old servers.  

We want to make sure that each server consistently reflects some full launch config though.  For example, if we have launch config A:

    - server configuration A
    - load balancers: 1, 2

And as it's scaling up, the user changes the launch config to B:

    - server configuration B
    - load balancers: 3, 4

We never want a server of configuration A to be attached to load balancers 3 and 4.

This is currently implemented by propagating the launch config in memory all the way through a launch server job.

(More on why customers may want this later)

##### Rolling update case
The desired load balancer state is always specified by the current launch config.

- if it is an old server, and out of date:
    - we create a new server that should be added to the new set of load balancers
    - we delete the old server (if it is already active, then we delete it later, after the new server is up)
- if the server configuration matches the current launch config's server args, we make sure it has been added to the current launch config's load balancers and removed from all other load balancers

##### Non-rolling update case

No matter whether the server is outdated or consistent with the current launch config, we look the desired loadbalancer state on a server by server basis:

- we can get this by storing the desired loadbalancer info in the metadata, and counting that as our source of truth for each server
- we can version launch configs, and store the launch config version as part of the metadata (this would require us to pass all launch configs that may still be relevant to the converge function, though, and for us to keep track of launch config relevancy).

We ensure that each server is indeed attached to all the configured load balancers in its desired load balancer state.

## Deleted servers

...