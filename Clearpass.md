## Allowing Specific Commands

I received a request to allow a service group to execute "show run interface" on Cisco Nexus devices.  However, they should not be allowed to execute any other variation of "show run" or "show start" or "config" or "debug".

To troubleshoot, first, we enabled a local user, which had the role of [TACACS+ Network Admin].
``Configuration > Identity > Local Users > BlahUser > Enable User``

Since we are dealing with Cisco Nexus Devices, we went to the Enforcement policy for Nexus switches and modified the rules to include a line for the local user to belong to the same enforcement profile as the requesting user.  This will allow us to mimic the user and test the access on our own. 
<pre>Configuration > Enforcement > Policies > Cisco Nexus Policy > Rules > 
Add a line for the local Blahuser to match the Actions column to the requesting user, for example Cisco Nexus RO</pre>

Navigate to the Cisco Nexus RO profile, and edit their commands.
<pre>Configuration > Enforcement > Profiles > Cisco Nexus RO Profile > Commands > Insert commands here.</pre>

The logic we ended up using was:
<pre>Command 1. show    Argument 1a. running-config interface.*     Permit    Deny Unmatched
                   Argument 1b. startup-config.*               Deny      Deny Unmatched
                   Argument 1c. running-config.*               Deny      Deny Unmatched
                   Argument 1d. .*                             Permit    Deny Unmatched
Command 2. ping    Argument 2a. .*                             Permit    Deny Unmatched</pre>

The logic for this should be:

1. allow show run int
2. block show run start anything
3. block show run anything else
4. allow show anything else
5. allow ping anything
6. block everything else

Another piece of that puzzle is that the switch needed to have the authorization configured to point to clearpass.  Here's the command that worked for us, assuming that the clearpass aaa server was already configured.
<pre>aaa authorization commands default group clearpass local</pre>

Once you're satisfied with the results, it's probably ideal to disable that local user again.

## Changing IP Address

Note: Updating the IP address will remove the static routes, so you need to re-add them.  Also, if you change the IP in the GUI, it will only accept one IP change at a time.  We did the MGMT IP update first.

``configure ip mgmt 156.55.10.159 netmask 255.255.255.128 gateway 156.55.10.129
configure ip data 156.55.15.25 netmask 255.255.255.192 gateway 156.55.15.1``

## Add Static Route

``network ip add mgmt -d <DST IP Address/Subnet Mask> -g <Gateway IP address>``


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

## Upgrading from 6.10 to 6.11

Link for reference: https://www.arubanetworks.com/techdocs/ClearPass/6.11/Installation-Guide/Content/UpgradeUpdate/Up-Installation-6-11-x.htm

Clearpass code underwent drastic changes, so you can't do a typical upgrade.  Instead, you need to build the clearpass from scratch on the new code.

Here are some key notes.  For the purposes of the discussion, I'm going to call the old boxes prod subscriber and publisher, and the new boxes eval publisher and eval subscriber.  Note, however, that the eval subscriber will actually be in publisher mode all the way up until the clustering at the end.  Also, I will continue referring to the eval boxes as eval even after they are moved into production.

Prep work:
- We had the legacy single-line format for the prod licenses, so we needed to open a TAC case to have that converted to the multi-line format.
- We created two VMs on the new code, with different IPs on the same networks as prod, and with temp eval licenses.
- DO NOT CLUSTER THE EVAL BOXES BEFOREHAND.  This caused a lot of problems that even reverting the snapshot couldn't fix.
- We backed up the config on both prod boxes, but we only restored the prod publisher onto the eval publisher.  We kept the eval subscriber as blank as possible with the intention of having the clustering provide the configuration later.
- We generated and imported new HTTPS RSA certificates for each eval box using the new name and without the IP in the SAN.  We also exported the prod certificate from the Trust List, and moved it into the Trust list on the eval boxes.
- Note the static routes on both boxes.

Cutover Window:
- Look for a device that auth'd into the prod subscriber (JAX).  We chose Panorama for our test. Test login to make sure it works now.  
- Shut down the prod subscriber vnics first (JAX).  Tested login to Panorama and make sure the access tracker shows it going to PHX.  Note: the access tracker was broken if I included JAX CP in the search.
- Shut down the prod publisher vnics (PHX).  Tested login to Panorama with AD (failed) and then with local auth (successful).
- With the vnics still shut down, update the IPs of the eval publisher to re-use the prod publisher's IPs.  You can only change one IP at a time in the GUI, so we did the mgmt IP first, and then the data IP.  Changing the data IP took a few minutes to restore.  Once it comes up, test your login back to Panorama.  It should work again with AD creds.
- Now change the IPs of the eval subscriber to re-use the IPs of the prod subscriber.  As with the publisher, we did mgmt IP first, and then the data IP.  Note that once you steal the mgmt IP, devices that point to JAX CP will be broken.
- Once the eval subscriber comes back online after the IP changes, update the static routes on both eval boxes.  We believe the static routes were removed during the IP change.  We wanted both mgmt networks to routes to each other over the mgmt networks for clustering.
- Once the static routes are in place, turn the eval subscriber into a subscriber of the eval publisher (which took over the prod function).
- When clustering completes, test panorama again.
- If testing looks okay, now import the converted licenses onto the eval boxes.
- Under the software updates section, we had to re-generate the API token to talk to clearpass.