Welcome to the nsrun wiki!

Experiments with linux network namespaces.

## The Problem

Because of COVID-19 I had to think about my work from home setup and using the VPN wisely.
This lead to different ideas, experiments and tools. One of this experiments is using a 
network namespace for VPN usage.

Split VPN setups may work but have several drawbacks. First of all the company policy may
not allow them. Other problems are keeping possible routing and network information up to
date especially in large coorporations with many independent teams.

## A Plan

My plan is to configure my graphical user interface ([swaywm](https://swaywm.org/)) in a way
to switch namespaces when calling applications.
This way I have dedicated "work only terminals" - they don't leak any data. On the other hand
I don't have the problem doing my arch linux updates via VPN which may be slow, also streams
don't need to go through the VPN at all.
For browsing the web distinct browser instances should be used. Here it may be useful to lock the
lock the browser even further - like putting it in a [firejail](https://firejail.wordpress.com/).

## Experiments

Coming from a very basic VPN setup using ntctl, openconnect, vpnc I tested following ways:

1. netctl, openconnect and vpnc "as is"
2. netctl, openconnect and vpnc "split VPN setup" using a vpnc wrapper script
3. netctl, openconnect and vpnc "network namespacing" using a modified version of David Woodhouses vpnc-script-sshd

### The network namespacing vpnc experiment

Let me first explain the way the vpnc-script-sshd works and how its intended usage is.
First of all, it is a replacement of the original vpnc script that will be used to setup the network
interfaces and routes. It does this in a different way.

It creates a new network namespace using `ip netns add $NETNSNAME`. It then creates two veth devices one
inside the other one outside the namespace. These are used to allow connect to namespaced daemons later on.
It also adds the vpn connection itself to the namespace.
The newly created veth interfaces will be configured, they get the adresses fec0::1/64 (namespaced)
and fec0::2/64 (global).
Inside the namespace a sshd and a dnsmasq server is started by default.

The suggested mode of operation is to use the namespaced sshd to connect to services inside your vpn.
Using `ssh [ec0::1]` and then going further from there. Of course you can also use ssh ProxyCommand to 
use it as an automatic jump host.
```
Host *.example.internal
          ProxyCommand ssh fec0::1 exec nc %h %p 
```
Other services like internal web sites can be connected using ssh as a SOCKS proxy like: `ssh -D 1080 fec0::1`.

Of course other services can be started inside the namespace - like an proxy server and other stuff.

#### Modifications
