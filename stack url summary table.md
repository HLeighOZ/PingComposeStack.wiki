| Service | URL | Description | Credentials | Expected Output |
| --- | --- | --- | --- | --- |
| Traefik | [https://traefik.ping.hml-lab.com/](https://traefik.ping.hml-lab.com/) <br/><br/> [https://traefik.ping.hml-lab.com/api](https://traefik.ping.hml-lab.com/api) | Traefik Dashboard / Admin API  <br/>Http redirected to https Let’s Encrypt wildcard Cert | admin /2FederateMore <br/>Based on ENV VAR TRAEFIK\_DASHBOARD\_CREDENTIALS defined in .env file | Web UI </br>JSON Response <pre><code> curl https://traefik.ping.hml-lab.com/api/http/routers -u admin:2FederateM0re  | jq -c '.[] | {name: .name, entryPoint: .entryPoints,  Host: .rule}'   % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
100   4164   0   4164   0      0 151.2k      0                              0
{"name":"catchall@docker","entryPoint":["https"],"Host":"Host(`*`)"}
{"name":"echo-server@docker","entryPoint":["https"],"Host":"Host(`echo.ping.hml-lab.com`)"}
{"name":"http-to-https@internal","entryPoint":["http"],"Host":"HostRegexp(`^.+$`)"}
{"name":"myapp@docker","entryPoint":["https"],"Host":"Host(`myapp.ping.hml-lab.com`)"}
{"name":"pa-admin@docker","entryPoint":["https"],"Host":"Host(`pa-admin.ping.hml-lab.com`)"}
{"name":"pa-engine@docker","entryPoint":["https"],"Host":"Host(`pa.ping.hml-lab.com`)"}
{"name":"pingdataconsole@docker","entryPoint":["https"],"Host":"Host(`pdc.ping.hml-lab.com`)"}
{"name":"pingdirectory@docker","entryPoint":["https"],"Host":"Host(`pd.ping.hml-lab.com`)"}
{"name":"pingfederate-admin@docker","entryPoint":["https"],"Host":"Host(`pf-admin.ping.hml-lab.com`)"}
{"name":"pingfederate@docker","entryPoint":["https"],"Host":"Host(`pf.ping.hml-lab.com`)"}
{"name":"traefik-secure@docker","entryPoint":["https"],"Host":"Host(`traefik.ping.hml-lab.com`)"}
{"name":"traefik@docker","entryPoint":["http"],"Host":"Host(`traefik.ping.hml-lab.com`)"}

</code></pre>

 |
| echo-server | [http://anyhostname.ping.hml-lab.com/anypath?anyqueryparam](http://anyhostname.ping.hml-lab.com/anypath?anyqueryparam) | Uses Traefik “catch-all” Redirect to HTTPS with Wildcard Cert Can be used to validate Traefik catch-all - with any host on subdomain - URL parameters dumped in response | None | \`curl -L http://someservice.ping.hml-lab.com/someresource?someparam |
| PingDirectory | [https://pd.ping.hml-lab.com/directory/v1/](https://pd.ping.hml-lab.com/directory/v1/) [https://myapp.ping.hml-lab.com/directory/v1/](https://myapp.ping.hml-lab.com/directory/v1/) | Directly through traefik to pingdirectory Via PingAccess which provides authentication | Administrator / 2FederateM0re | \`curl -L https://myapp.ping.hml-lab.com/directory/v1/ |
|   | ldaps://ping.hml-lab.com:636 | LDAPS Access to PD via Traefik LDAPS Router. Uses trusted Wildcard Cert Note - no hostname required - any LDAPS request reaching Traefik is forwarded to PingDirectory | cn=administrator:2FederateM0re | `curl -u "cn=administrator:2FederateM0re" ldaps://ping.hml-lab.com:636/dc=example,dc=com?hasSubordinates,objectClass?one?(objectClass=*) &#13;DN: ou=people,dc=example,dc=com &#13;objectClass: top objectClass: organizationalUnit DN: ou=Groups,dc=example,dc=com objectClass: top objectClass: organizationalUnit DN: ou=consents,dc=example,dc=com objectClass: top objectClass: organizationalUnit DN: ou=oauthClients,dc=example,dc=com objectClass: top objectClass: organizationalUnit DN: ou=grants,dc=example,dc=com objectClass: top objectClass: organizationalUnit DN: ou=sessions,dc=example,dc=com objectClass: top objectClass: organizationalUnit` |