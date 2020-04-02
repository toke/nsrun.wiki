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