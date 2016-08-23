There are times when a group will ERROR with following reason:
```
"errors": [
                {
                    "message": "Could not find health monitor configuration of Cloud Load Balancer 114831"
                }
```
even though CLB 114831 is not part of the group launch config. This happens when the following sequence occurs:

1. Scaling group is created with CLB 114831
2. Server(s) `{s1, s2}` are created and added to above CLB. Autoscale **remembers** that `s1` and `s2` are added to CLB 114831 by having `'rax:autoscale:lb:CloudLoadBalancer:114831': '[{"port": 443}]'` metadata on the servers. There will be a separate entry for each CLB that the server is supposed to be in.
3. Scaling group's launch config is updated with another CLB (say 114832)
4. CLB 114831 is deleted.
5. Autoscale's selfhealer notices that `s1` and `s2` are not in CLB 114831 and tries to add them again.
6. Autoscale does not find CLB 114831 and ERRORs the group.

To **fix** this problem, please update metadata of servers `s1` and `s2` to `'rax:autoscale:lb:CloudLoadBalancer:114832': '[{"port": 443}]'` (updated CLB) and [trigger convergence](https://developer.rackspace.com/docs/autoscale/v1/developer-guide/#trigger-convergence). Autoscale will put `s1` and `s2` in CLB 114832. If group has more than one CLB then there needs to be another metadata entry for that CLB. 

To **avoid** this problem one must not delete the old CLB. Whenever CLB is changed in launch config all the servers in the group needs to be replaced with new ones so that they can be added to new CLB and old ones removed from old CLB. For example, if there are 5 servers in the group execute "scale up by 5" policy and "scale down by 5" policy. After doing this old CLB can be deleted.