We need to figure out how we'll get all the relevant information about load balancers during convergence.

We need to know:

- what load balancers are being managed by the group
- what load balancers may have *previously* been managed by the group
  - (so that if a server goes away after a launch config change we know to delete it from the LB)
- maybe some other stuff



    cyli: I guess here's a question:  what if a user removes a server from a lb and adds it to another lb not associated with a group?  do we fix that?
    cyli: (and how do we fix that?  do we just put it back on the desired lb, without removing it from the other lb?)

