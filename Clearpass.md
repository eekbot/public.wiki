## Add Static Route

<pre>network ip add mgmt -d \<DST IP Address/Subnet Mask> -g \<Gateway IP address\></pre>


## View Routing Table

<pre>[appadmin@PHXMITCP02]# network ip list
=======================================================================
                        IP Rule Information
-----------------------------------------------------------------------
0:      from all lookup local
220:    from all lookup 220
10020:  from all to 156.55.10.128/25 lookup mgmt
10040:  from 156.55.10.169 lookup mgmt
32766:  from all lookup main
32767:  from all lookup default

=======================================================================
                  Route Information for Table main
-----------------------------------------------------------------------
default via 156.55.15.1 dev eth1
default via 156.55.15.1 dev eth1 proto static metric 105
127.17.0.0/16 dev docker0 proto kernel scope link src 127.17.0.1 linkdown
156.55.10.128/25 dev eth0 proto kernel scope link src 156.55.10.169 metric 104
156.55.15.0/26 dev eth1 proto kernel scope link src 156.55.15.35 metric 105

=======================================================================
                 Route Information for Table static
-----------------------------------------------------------------------

=======================================================================
                  Route Information for Table mgmt
-----------------------------------------------------------------------
default via 156.55.10.129 dev eth0
156.55.10.128/25 dev eth0 scope link src 156.55.10.169

=======================================================================
                  Route Information for Table data
-----------------------------------------------------------------------
default via 156.55.15.1 dev eth1
156.55.15.0/26 dev eth1 scope link src 156.55.15.35

=======================================================================
               Route Information for Table IPSec(220)
-----------------------------------------------------------------------

=======================================================================</pre>