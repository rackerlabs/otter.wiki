# User Model

In our view, what users want most of all out of an auto-scaling system is to always have the correct capacity without manual intervention.

There are a number of edge-cases surrounding issues of configuration - what image servers are using, what load balancers that servers are attached to, and so on.  While it might be useful for autoscale to help manage the configuration of the group and make sure it is up-to-date, users will have differing expectations about what is supposed to happen and may have assumptions from the first version of autoscale.

# Convergence To Capacity

Otter will always try to make sure that the current state of the scaling group, in terms of capacity, is accurately reflected by the current state of the real world.  However, it will only make adjustments to the state of the world in terms of load balancer associations, server images, and so on, when it needs to otherwise adjust things to meet capacity requirements.

## Desired Behavior

When a user requests a scaling group of a particular size, Otter will provision servers until the group meets that size.

Servers will always be provisioned using the newest configuration.  "provisioning" includes both creating the server itself and creating the load balancer associations reflected by the scaling group's current state.

When servers disappear for any reason - hardware failures, Compute API failures, users manually deleting them - Otter should notice and re-provision servers to meet the capacity requirements specified by the scaling group.

## Eventually Eventual Consistency

Otter should not delete servers from an old launch configuration without being explicitly told to.  Its goal is to arrive at the desired capacity as quickly as possible, and provisioning and de-provisioning servers to adjust configuration will make it take longer to get to a quiescent state with that capacity.

However, all things being equal, Otter should prefer to move towards a more accurate and current configuration whenever it otherwise needs to make changes.

Therefore, during a scale down, it should always preferentially delete:

  1. building servers, so as to arrive at the scaled-down state as quickly as possible (since it's not clear how long a given server may remain building)
  2. the oldest servers, so as to *eventually* cycle through any outdated configurations.

If a launch configuration changes, and the user wishes to use autoscale to execute a "rolling update", they can simply scale up to their desired capacity and start deleting any servers with an undesirable configuration.  They may execute this as a scale-up/scale down via Otter's API or simply delete servers directly from Compute.

## Out-of-band misconfigurations

If a server is in an out-of-date configuration, and an out-of-band change is made with the server's load balancer configuration, Otter will do its best to correct that configuration *without* re-provisioning it entirely, and while maintaining its original load balancer configuration.

# Examples

```
LBs     = {'lb1': ['server1', 'server2']}
Servers = 'server1', 'server2'
Desired = 2, lb=lb1
```
Convergence does nothing.

```
LBs     = {'lb1': ['server1', 'server2'], 'lb2': []}
Servers = 'server1', 'server2'
Desired = 2, lb=lb2
```
Convergence does nothing. server1 and server2 are left associated with lb1.

```
LBs     = {'lb1': ['server1', 'server2'], 'lb2': []}
Servers = 'server1', 'server2'
Desired = 3, lb=lb2
```
Convergence adds a server and associates it with lb2. server1 and server2 are left associated with lb1.
