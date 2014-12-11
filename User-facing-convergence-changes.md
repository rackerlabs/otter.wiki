# Convergence

With an upcoming release of Otter, we will be changing otter's behavior to something we call "convergence". This means otter will try to continuously converge to the desired state of the scaling group, instead of manipulating servers only once. When this convergence process starts, it will continue until the desired number of servers are in the `ACTIVE` state.

The convergence process is currently started when executing a policy. In the future, we will also automatically start the convergence process for you when otter receives internal event notifications about your servers.

There are a number of ways this will improve failure modes. For example:

- If a server fails to start, Auto Scale will no longer eventually "forget" about the server. Instead, it will continually try to attain the desired number of `ACTIVE` servers. This can happen when users specify an invalid launch configuration, or when they exceed their quota in Cloud Servers, or due to transient errors in Cloud Servers.
- If a server becomes inactive (for example, it goes into an `ERROR` state, or it is manually deleted), it will be replaced. For example, consider a group with a capacity of 5 servers. One server goes away, and then a policy is executed that adds 5 servers. Otter previously would have created 5 servers, but, under convergence, otter will realize that there were supposed to be 5 servers to begin with, so it will create 6 servers to meet the desired total of 10 servers.
