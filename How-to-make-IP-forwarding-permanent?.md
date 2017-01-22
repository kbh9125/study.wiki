Permanent setting using /etc/sysctl.conf

If we want to make this configuration permanent the best way to do it is using the file /etc/sysctl.conf where we can add a line containing net.ipv4.ip_forward = 1

```
/etc/sysctl.conf:
net.ipv4.ip_forward = 1
```
If you already have an entry net.ipv4.ip_forward with the value 0 you can change that to 1.

To enable the changes made in sysctl.conf you will need to run the command:
```
sudo sysctl -p /etc/sysctl.conf
```
On RedHat based systems this is also enabled when restarting the network service:

service network restart
and on Debian/Ubuntu systems this can be also done restarting the procps service:
```
sudo /etc/init.d/procps restart
```
Source: How to Enable IP Forwarding in Linux