# User Model

In our view, what users want most of all out of an auto-scaling system is to always have the correct capacity without manual intervention.

There are a number of edge-cases surrounding issues of configuration - what image servers are using, what load balancers that servers are attached to, and so on.  While it might be useful for autoscale to help manage the configuration of the group and make sure it is up-to-date, users will have differing expectations about what is supposed to happen and may have assumptions from the first version of autoscale.

# Convergence To Capacity

## Desired Behavior

When a user requests a scaling group of a particular size, Otter will provision servers until the group meets that size.

Servers will always be provisioned using the newest configuration.  "provisioning" includes both creating the server itself and creating the load balancer associations reflected by the scaling group's current state.

When servers disappear for any reason - hardware failures, Nova API failures, users manually deleting them - Otter should notice and re-provision servers to meet the capacity requirements specified by the scaling group.
