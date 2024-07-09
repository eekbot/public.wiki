# RANCID

Update yum database
<pre>sudo yum makecache

## Install RANCID

sudo yum -y install rancid

Ran into this error:
Downloading packages:
warning: /var/cache/yum/x86_64/7/epel/packages/perl-LockFile-Simple-0.208-1.el7.noarch.rpm: Header V3 RSA/SHA256 Signatur            e, key ID 352c64e5: NOKEY
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-7

[root@phpipam ~]# sudo yum -y --nogpgcheck install rancid

[root@phpipam ~]# groupadd backup
You have mail in /var/spool/mail/root
[root@phpipam ~]# useradd -g backup -c "Device Backups" -d /home/rancid rancid
useradd: user 'rancid' already exists

[root@phpipam ~]# usermod -g backup -c "Device Backups" -d /home/rancid rancid
useradd: user 'rancid' already exists

[root@phpipam rancid]# cp /usr/share/rancid/cloginrc.sample /home/rancid/.cloginrc
[root@phpipam rancid]# ls -al
total 16
drwx------  2 rancid backup   79 Apr  4 08:56 .
drwxr-xr-x. 4 root   root     37 Apr  3 22:01 ..
-rw-------  1 rancid backup   18 Apr  3 22:01 .bash_logout
-rw-------  1 rancid backup  193 Apr  3 22:01 .bash_profile
-rw-------  1 rancid backup  231 Apr  3 22:01 .bashrc
-rw-r--r--  1 root   root   3948 Apr  4 08:56 .cloginrc
[root@phpipam rancid]# chmod 0640 /home/rancid/.cloginrc
You have mail in /var/spool/mail/root
[root@phpipam rancid]# chown -R rancid:backup /home/rancid/.cloginrc
[root@phpipam rancid]# chown -R rancid:backup /usr/share/rancid/
[root@phpipam rancid]# chmod 775 /usr/share/rancid/
[root@phpipam rancid]# su - rancid

[root@phpipam rancid]# yum install --nogpgcheck cvs
Loaded plugins: fastestmirror, langpacks

[rancid@phpipam ~]$ /bin/rancid-cvs
[rancid@phpipam ~]$ ls -al /var/rancid
total 16
drwxr-x---   6 rancid rancid  121 Apr  4 10:24 .
drwxr-xr-x. 23 root   root   4096 Apr  4 10:24 ..
-rw-r--r--   1 rancid rancid   18 Mar 31  2020 .bash_logout
-rw-r--r--   1 rancid rancid  193 Mar 31  2020 .bash_profile
-rw-r--r--   1 rancid rancid  231 Mar 31  2020 .bashrc
drwxrwxr-x   3 rancid backup   21 Apr  4 10:24 CVS
drwxr-x---   3 rancid backup   95 Apr  4 10:13 Firewalls
drwxr-x---   3 rancid backup   95 Apr  4 10:13 Routers
drwxr-x---   3 rancid backup   95 Apr  4 10:13 Switches


# APPARENTLY THERE WAS ALREADY AN HOURLY CRON RUNNING FOR RANCID, SO I MODIFIED THAT TO MAKE IT DAILY INSTEAD
phxmitpipam02 /etc/cron.d # vi rancid
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
HOME=/var/rancid
# Run config differ hourly
2 4 * * * rancid /usr/libexec/rancid/rancid-run
3 3 * * * rancid /usr/bin/find /var/log/rancid -type f -mtime +30 -exec /usr/bin/rm {} \;


# MAIL SETUP
# You want to add to /etc/postfix/virtual the line (notice, no colon):

rancid-mygroup              user@contoso.com
rancid-mygroup@contoso.com  user@contoso.com  

Then create the hash:

postmap hash:/etc/postfix/virtual

Then add line to /etc/postfix/main.cf:

virtual_alias_maps = hash:/etc/postfix/virtual

# Restart Postfix and test. Emails sent to rancip-mygroup should get sent to user@contoso.com.

SERVERBLAH /root # systemctl restart postfix


# TEST AGAINST A DEVICE THAT DOESN'T WORK
SERVERBLAH /root # sudo su - rancid
Last login: Tue Jul  9 14:36:22 MST 2024 on pts/0

[rancid@SERVERBLAH ~]$ rancid-run -r deviceblah01
[rancid@SERVERBLAH ~]$ exit
</pre>


## Monitoring Opengear devices

Official link for reference:  https://opengear.zendesk.com/hc/en-us/articles/216369543-RANCID-Support

Summary of steps in the link:
1) Download the zip file in the link, and move the contents of the zip file (oglogin, ograncid, and ssh-serial-console-wrapper) into the same directory as clogin.  In my case, it was /usr/libexec/rancid
2) Edit the rancid.types.conf file with these two lines:
opengear;script;ograncid
opengear;login;oglogin 
3) Add devices with the device type "opengear"