| Service | URL | Description | Credentials | Expected Output |
| --- | --- | --- | --- | --- |
| Traefik | [https://traefik.ping.hml-lab.com/](https://traefik.ping.hml-lab.com/)  
  
[https://traefik.ping.hml-lab.com/api](https://traefik.ping.hml-lab.com/api) | Traefik Dashboard / Admin API   
Http redirected to https Let’s Encrypt wildcard Cert | admin /2FederateMore   
Based on ENV VAR TRAEFIK\_DASHBOARD\_CREDENTIALS defined in .env file | 
Web UI JSON Response

```
 curl https://traefik.ping.hml-lab.com/api/http/routers -u admin:2FederateM0re
```

 |
| echo-server | [http://anyhostname.ping.hml-lab.com/anypath?anyqueryparam](http://anyhostname.ping.hml-lab.com/anypath?anyqueryparam) | Uses Traefik “catch-all” Redirect to HTTPS with Wildcard Cert Can be used to validate Traefik catch-all - with any host on subdomain - URL parameters dumped in response | None | \`curl -L http://someservice.ping.hml-lab.com/someresource?someparam |
| PingDirectory | [https://pd.ping.hml-lab.com/directory/v1/](https://pd.ping.hml-lab.com/directory/v1/) [https://myapp.ping.hml-lab.com/directory/v1/](https://myapp.ping.hml-lab.com/directory/v1/) | Directly through traefik to pingdirectory Via PingAccess which provides authentication | Administrator / 2FederateM0re | \`curl -L https://myapp.ping.hml-lab.com/directory/v1/ |
|   | ldaps://ping.hml-lab.com:636 | LDAPS Access to PD via Traefik LDAPS Router. Uses trusted Wildcard Cert Note - no hostname required - any LDAPS request reaching Traefik is forwarded to PingDirectory | cn=administrator:2FederateM0re | `curl -u "cn=administrator:2FederateM0re" ldaps://ping.hml-lab.com:636/dc=example,dc=com?hasSubordinates,objectClass?one?(objectClass=*) &#13;DN: ou=people,dc=example,dc=com &#13;objectClass: top objectClass: organizationalUnit DN: ou=Groups,dc=example,dc=com objectClass: top objectClass: organizationalUnit DN: ou=consents,dc=example,dc=com objectClass: top objectClass: organizationalUnit DN: ou=oauthClients,dc=example,dc=com objectClass: top objectClass: organizationalUnit DN: ou=grants,dc=example,dc=com objectClass: top objectClass: organizationalUnit DN: ou=sessions,dc=example,dc=com objectClass: top objectClass: organizationalUnit` |