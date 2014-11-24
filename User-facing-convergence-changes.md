# Convergence

With an upcoming release of Otter, we will be changing the behavior of the auto-scaling logic to make it more reliable in the face of errors, using a behavior we call "convergence".

When convergence is fully implemented, any time Otter decides to spin up or destroy servers, it will try to converge to the desired state, instead of simply adding or removing some number of servers from the current set based on whatever exists at the time. Otter will continue to try to converge to the desired number of servers until it's met. Any time a policy is executed, convergence will start.

There are a number of cases where this will have a different effect:

- if a server fails to start due to either a configuration error or an error in the upstream cloud servers service, Otter will not "forget" about the server like it does now, but will continually try to converge to the desired number of servers until there are that number of servers in the ACTIVE state. This case often happens when users specify an invalid launch configuration, or when they exceed their quota in Cloud Servers.
- if a server is deleted without Otter's knowledge, then the next time Otter tries to change the number of servers, it will compensate for that deletion. For example, if a group had 5 servers, and one of them was deleted by the user without Otter's knowledge, and then a policy is executed that adds 5 servers, Otter will create 6 servers to meet the desired number of 10 servers.
- if a server goes into an ERROR state after it has already been successfully started, then just as for a deleted server, Otter will recreate that server to compensate for its loss upon the next policy execution.



## Rolling Updates

This new behavior will allow customers to perform rolling updates to their cloud server configurations in a controlled way when they couldn't before. By deleting a server manually (through the API or through the Rackspace Cloud Servers web interface) and then starting a convergence, a user can gradually replace their existing servers with new ones under a different configuration.

For example, if a user has 10 servers with an "old" launch configuration, then the user could perform the following steps to gradually switch them to a new launch configuration:

- update the launch configuration in the Otter scaling group
- delete one server using the API or web interface
- manually execute a policy that makes no change (adds 0 servers), and Otter will replace that deleted server with a new one, using the new launch configuration
- continue deleting servers and executing the policy until they're all replaced.

Any automatic policy executions that happen during this procedure should not negatively interfere with the process, and will use the new launch configuration to create new servers.