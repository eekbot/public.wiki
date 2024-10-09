## How Log In With Local Admin Credentials

Use this as your username, and then use your admin password:  

<pre>apic#fallback\admin</pre>

## Obtain a List of All EPGs

<pre>apic01# moquery -c fvAEPg | egrep "^dn\ "</pre>

## CIMC Upgrade

Directions upgrading CIMC using HUU (Host Upgrade Utility)
https://www.cisco.com/c/en/us/td/docs/unified_computing/ucs/c/sw/lomug/2-0-x/3_0/b_huu_3_0_1/b_huu_2_0_13_chapter_011.html

Another link to upgrade the CIMC with pictures (and lists the default password):
https://community.cisco.com/t5/data-center-documents/apic-cimc-upgrade-procedure/ta-p/3216002

Brief summary of steps:
  1) Power down APIC in GUI; System > Controllers > Right-click APIC > shutdown (best to perform from a different APIC than the one you're shutting down)
  2) Log into CIMC KVM and mount UCE image to DVD
    a. Go to Virtual Media > Activate
    b. Virtual Devices > Virtual Media
    c. Map CD/DVD to Mount UCE image to DVD via CIMC KVM (browse to where you stored your image)
  3) Power On and mash F6, and boot from DVD (wait about 25 min)
  4) When the Cisco Host Utility appears:  Click Update all (wait about 20 min)
  5) Click Exit when updates are done (wait about 40 min)