## Disable Weak Ciphers on Palo Alto

https://live.paloaltonetworks.com/t5/general-topics/disable-weak-cipher-suites-for-ssl-tls-and-ssh/td-p/388126

```python
# DONE ON PANORAMA
set template blah-template config  vsys vsys1 ssl-tls-service-profile blah-ssl-prof protocol-settings auth-algo-sha1 no

# DIRECTLY ON FIREWALL
set shared ssl-tls-service-profile GlobalProtect protocol-settings auth-algo-sha1 no
set shared ssl-tls-service-profile GlobalProtect protocol-settings keyxchg-algo-rsa no
```