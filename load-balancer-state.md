We need to figure out how we'll get all the relevant information about load balancers during convergence.

We need to know:

- what load balancers are being managed by the group
- what load balancers may have *previously* been managed by the group
  - (so that if a server goes away after a launch config change we know to delete it from the LB)
- maybe some other stuff



    cyli: I guess here's a question:  what if a user removes a server from a lb and adds it to another lb not associated with a group?  do we fix that?
    cyli: (and how do we fix that?  do we just put it back on the desired lb, without removing it from the other lb?)

---

## Discussion between Glyph and Ying and Manish:

`load_balancers_with_cheese` is probably just all the load balancers for the tenant, or just an optimized list if there are load balancers we know don't matter.  The point is for `converge` to take a complete state of the world.

This is so that converge can check that:

1. the load balancers specified in the launch config indeed still exist
2. that all the servers are on the right load balancers already in a single load balancers call.

### The flow for load balancers work (2, from above) is:

- converge builds a mapping of which servers are on which load balancers (and what the node ids are) based on each server's IP
- given this mapping and each server's desired load balancer state (more on this later), build a series of `IStep`s
- note that given that the load balancers will give 422 for some seconds after an update, rather than build a single `IStep` for each node change, converge can group all the adds and deletes for a particular load balancer and then issue a single add call and/or a single delete call to each load balancer

### Desired load balancer state of a server
If we only support rolling updates, then this is simple:

- if it is an old server, and out of date, we ignore it or delete it.
- if it is a server with wrong load balancer info, we correct it
- the desired state is always specified by the current launch config

However, we may have to support non-rolling updates (more on this later).  If so the desired state can come from two places...
(work in progress)

