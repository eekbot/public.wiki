RANCID

Update yum database
<pre>sudo yum makecache</pre>

Install RANCID

sudo yum -y install rancid

Ran into this error:
Downloading packages:
warning: /var/cache/yum/x86_64/7/epel/packages/perl-LockFile-Simple-0.208-1.el7.noarch.rpm: Header V3 RSA/SHA256 Signatur            e, key ID 352c64e5: NOKEY
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-7

[root@phpipam ~]# sudo yum -y --nogpgcheck install rancid

