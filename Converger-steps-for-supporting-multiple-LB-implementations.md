# Preface

All work so far in Otter, both job-oriented and convergent, assumes using Cloud Load Balancers. However, we are adding support for RCv3 (#739) As you might expect, going from 1 to 2 means solving a lot of problems that 2 to 3, or 3 to 4 won't have to solve.

This can be problematic because these what would balancer implementations do not necessarily take the same arguments. For example, Cloud Load Balancers uses ServiceNet IP, whereas RCv3 takes a server ID. When trying to adjust old functions to support both systems, a pattern emerges:

- IPs should be replaced with server dicts (as returned from Nova). This is because these contain sufficient information to identify the server for both CLB and RCv3 (and, presumably, any other LB system, since it contains all identifying information for that server).
- Load balancer IDs should be replaced with load balancer configs. This is because you need to know the load balancer's type in order to know what endpoint/API to use to manipulate it.

Examples of where this has been done in order to support RCv3: #737, #738.

This document deals with how the converger needs to change in order to support multiple load balancer types, including RCv3.

# Current situation

Currently ISteps are fairly specific. E.g. the step for adding or removing from load balancers is specific to CLB. The obvious thing to do to support new things (like RCv3) is to add more such steps. This has issues:

1. New LB implementations will require implementing a bunch of steps. (not too bad)
2. This makes testing convergence functions (like load balancer convergence) more difficult, because you have to test it for every kind of load balancer.

# Suggested fix: generic steps

One suggested way to fix this is to have a generic `AddToLoadBalancer` step, which takes a load balancer configuration, a server info dictionary as returned by Nova, and a specific configuration dict (for stuff like draining).

> Manish - Will storing dict causing equality issues when writing tests? 

> lvh - I don't think so. `dict` eq semantics seem appropriate here. If we do need some particular eq semantics (like ignoring certain attributes), we can always write another class using `characteristic`. Any particular issue you're thinking of?

This can be compiled down to specific requests, because it contains enough information for any load balancer type (e.g. server id for RCv3, but IPs for CLB; but it also has the entire LB config, so it knows which endpoint to hit).

This has the benefit that load balancer convergence logic becomes easier to test, and independent from specific load balancer types.
 
So far, when discussing this, this has been called *abstract* vs *concrete*. These terms are not very precise. An instance of the "abstract" `AddServerToLoadBalancer` step describes adding a specific server to a specific load balancer, and is therefore exactly as concrete as a `AddServerToCLB` step. The only difference is whether or not different LB types get different step types. Because of this, "narrow" and "wide", or "generic" and "specific" steps would be better terms. (I like "generic".)