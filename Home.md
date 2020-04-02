## VPN using namespaces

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

## Experiments - Discussion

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

#### Considerations

DNS lookups are usually be done by the underlying libc using /etc/resolv.conf. If we only have one
global resolv.conf and need independent DNS servers for VPN and non-VPN usage we should consider running
two dnsmasq instances - one inside the namespace and another global one listening both to 127.0.0.1 - with
the joy of namespaces this is possible. The resolv.conf then just points to 127.0.0.1 and always uses
the correct dnsmasq instance.
Another way would be to overlay or bind mount another resolv configuration within the namespace. Firejail
is using this approach.

#### Joining the network namespace

Of course we are able to let other programs join this namespace later on.

##### ip netns

This can be done using `sudo ip netns exec $NETNSNAME /usr/bin/program`. Other ways are using
`nsenter`, `firejail` or manually bind mounting the /proc/PID/ns/net from a namespaced process
to /proc/$$/ns/net. This way we can run arbitrary programs namespaced. One of the Problems
is that a namespace can only be changed using root privileges. So when using the basic tools
(ip netns) to run a program as a user we need to do something like:
`sudo ip netns exec $NETNSNAME /usr/bin/su -c /usr/bin/bash - $USERNAME`. Using this to run many programs
like terminals or shells leads to many useless entries in the process table. We can't simple `exec` them.

##### nsenter
Using `nsenter` is similar but nicer:
`sudo /usr/bin/nsenter --net=/var/run/netns/$NETNSNAME -S $UID /usr/bin/bash`
This get's rid of using `su` but still uses sudo. nsenter can do a lot more - like joining other namespaces
like IPC, Mount, PID, User, UTS, …

##### firejail

Next in the zoo: `firejail`
`firejail --name="vpn-bastion" --hostname="vpn-bastion" --noprofile --netns="$NETNSNAME" -- /usr/bin/bash`
In this example I did not only joined the namespace but also modified the hostname inside of it using a
UTS namespace. 
Firejail does a lot more behind the scenes - it creates a complete sandbox, we can't even see processes
outside of it using `ps x`. It should be possible to configure firejail in a way to make it usable
for users without administration privileges.

##### nsjail

##### nsrun - (this one)

nsrun was written in order to understand the namespacing concept and write a program as simple as
possible and just to be able to run a program in another network namespace by an ordinary user.
Since it is not possible to do this via simple shell scripting (setuid and setcap is problematic) I wrote
a simple C program.
It should be possible to use it in a wrapper script and just use `exec` to run (for example)
terminal emulators in it. The current implementation is simple and (hopefully) will not expose
new threads in comparison to a situation with a global namespace.

One possible usage scenario is using a wrapper script like:

```shell
#!/usr/bin/sh
: "${NNS:=default}"

export NNS

case $NNS in
    default) exec $@ ;;
    *) exec /usr/local/bin/nsrun /var/run/netns/$NNS $@ ;;
esac
```
This exposes the namespace name in an environment variable NNS and executes programs.
It can be called like `NNS=vpnns $HOME/.local/bin/nswrapper /usr/bin/alacritty` and it
will run alacritty inside the namespace vpnns (if it is available).

Within my desktop environment (I use [sway](https://swaywm.org)) I can switch namespaces:

```i3wm
set $mode_ns "Namespace (v)pn (n)one"
mode $mode_ns bindsym {
    v           set $NNS vpnns   ; mode "default"
    n           set $NNS default ; mode "default"
    Return      mode "default"
    Escape      mode "default"
}
bindsym $mod+Shift+n mode $mode_ns
$mod+Shift+Return       exec NNS=$NNS $HOME/.local/bin/nsrun /usr/bin/alacritty --class=NS_$NNS
```
This way I can press MOD-Shift-n + v to switch the VPN mode to vpn and then when using
the keybinding MOD-Shift-Return start my terminal inside the selected namespace. Of course other
programs can be prefixed with nsrun too.

I also added the environment variable NNS to my Prompt so see what namespace is active. I planned
to change the border color of my windows according to the namespace but currently
this is [not possible](https://github.com/swaywm/sway/issues/3177).


## Tools

* iputils
* nsenter
* firejail
* nsjail
