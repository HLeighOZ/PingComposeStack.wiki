# Service: Traefik
## URL
https://traefik.ping.hml-lab.com/ </br>
https://traefik.ping.hml-lab.com/api
## Description
* Traefik Dashboard / Admin API
* http redirected to https
* Let’s Encrypt wildcard Cert

## Credentials
`admin /2FederateMore` </br>
Based on ENV VAR TRAEFIK_DASHBOARD_CREDENTIALS defined in .env file
## Expected Output
Traefik Dashboard / WebUI <br/>
For API:  <br/>
```shell
 curl https://traefik.ping.hml-lab.com/api/http/routers -u admin:2FederateM0re | jq -c '.[] | {name: .name, entryPoint: .entryPoints,  Host: .rule}' 
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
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

```
# Service: echoServer
## URL
## Description
## Credentials
## Expected Output
```shell
```
# Service: PingDirectory
## URL
## Description
## Credentials
## Expected Output
```shell
```