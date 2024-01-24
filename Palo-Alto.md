## Disable Weak Ciphers on Palo Alto

https://live.paloaltonetworks.com/t5/general-topics/disable-weak-cipher-suites-for-ssl-tls-and-ssh/td-p/388126

```python
set template gnb-28256-jax-ns config  vsys vsys1 ssl-tls-service-profile gnb-ssl-prof-gp-jax protocol-settings auth-algo-sha1 no
```