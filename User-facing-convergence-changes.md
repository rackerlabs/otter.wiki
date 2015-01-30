For a slightly more formal specification of Otter's behavior under convergence, see [[Convergence Specification]].


With an upcoming release of Otter, we will be changing otter's behavior to something we call "convergence". This means otter will try to continuously converge to the desired state of the scaling group, instead of manipulating servers only once. When this convergence process starts, it will continue until the desired number of servers are in the `ACTIVE` state.

The convergence process is currently started when executing a policy. In the future, we will also automatically start the convergence process for you when otter receives internal event notifications about your servers.

There are a number of ways this will improve failure modes. For example:

- If a server fails to start, Auto Scale will no longer eventually "forget" about the server. Instead, it will continually try to attain the desired number of `ACTIVE` servers. This can happen when users specify an invalid launch configuration, or when they exceed their quota in Cloud Servers, or due to transient errors in Cloud Servers.
- If a server becomes inactive (for example, it goes into an `ERROR` state, or it is manually deleted), it will be replaced. For example, consider a group with a capacity of 5 servers. One server goes away, and then a policy is executed that adds 5 servers. Otter previously would have created 5 servers, but, under convergence, otter will realize that there were supposed to be 5 servers to begin with, so it will create 6 servers to meet the desired total of 10 servers.
- If a user makes manual load balancer changes to autoscaled servers (such as moving them to a different load balancer, or just adding them to a load balancer autoscale does not know about), autoscale will will revert said change and make sure they are ONLY on the load balancers they were configured to be on.

The group's behavior will remain the same in the following ways:
- Load Balancer (LB) change: If group's LB configuration in launch configuration is changed then only newly created servers will be configured to use the new LB. For example, say a group had 5 servers (s1 to s5) configured with CLB 1. Now changing CLB from 1 to 2 and executing policy of "scale up by 1" will create 1 new server (s6), which will be put in CLB 2, and existing servers (s1 to s5) will be left on CLB 1.
- Server config change: When server launch config is changed then any new servers created from then on will be based on new launch config. Existing servers will not be touched. However, oldest servers will be deleted when scaling down as it is now. Please note that this is not typical [rolling update feature](http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/using-features.rollingupdates.html) that will keep creating new servers and deleting old ones until all the servers are as per new config. That is a feature we are considering and may be implemented in future. 