> [!NOTE]
> * Throughout this document - I have used my deployed "stack subdomain" of "ping.hml-lab.com" - in your deployment - this should be replaced by your own subdomain
> * curl examples use "-sL" to run in silent mode - not displaying progress - and following redirects


# Service: Traefik
## URL
https://traefik.ping.hml-lab.com/ <br/>
https://traefik.ping.hml-lab.com/api
## Description
* Traefik Dashboard / Admin API
* http redirected to https
* Let’s Encrypt wildcard Cert used
## Credentials
`admin /2FederateMore` <br/>
Based on ENV VAR TRAEFIK_DASHBOARD_CREDENTIALS defined in .env file
## Expected Output
Traefik Dashboard / WebUI <br/>
For API:  <br/>
```shell
 curl -sL https://traefik.ping.hml-lab.com/api/http/routers -u admin:2FederateM0re | jq -c '.[] | {name: .name, entryPoint: .entryPoints,  Host: .rule}'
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
# Service: echo-server
## URL
http://anyhostname.ping.hml-lab.com/anypath?anyqueryparam
## Description
* Uses Traefik “catch-all” 
* Redirect to HTTPS with Wildcard Cert
* Can be used to validate Traefik catch-all - with any host on subdomain - URL parameters dumped in response
## Credentials
n/a
## Expected Output
```shell
 curl -sL http://someservice.ping.hml-lab.com/someresource?someparam  | jq 
{
  "host": {
    "hostname": "someservice.ping.hml-lab.com",
    "ip": "::ffff:172.19.0.3",
    "ips": []
  },
  "http": {
    "method": "GET",
    "baseUrl": "",
    "originalUrl": "/someresource?someparam",
    "protocol": "http"
  },
  "request": {
    "params": {
      "0": "/someresource"
    },
    "query": {
      "someparam": ""
    },
    "cookies": {},
    "body": {},
    "headers": {
      "host": "someservice.ping.hml-lab.com",
      "user-agent": "curl/8.18.0",
      "accept": "*/*",
      "x-forwarded-for": "192.168.20.141",
      "x-forwarded-host": "someservice.ping.hml-lab.com",
      "x-forwarded-port": "443",
      "x-forwarded-proto": "https",
      "x-forwarded-server": "c63de03ea510",
      "x-real-ip": "192.168.20.141",
      "accept-encoding": "gzip"
    }
  },
  "environment": {
    "PATH": "/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
    "HOSTNAME": "d8a806e1ded8",
    "NODE_VERSION": "20.11.0",
    "YARN_VERSION": "1.22.19",
    "HOME": "/root"
  }
}
```
# Service: PingDirectory
## URL
* https://pd.ping.hml-lab.com/directory/v1/  (direct via Traefik)
* https://myapp.ping.hml-lab.com/directory/v1/  (via PingAccess)
## Description
Can connect either:
* Directly through traefik to pingdirectory using Traefik for HTTP Termination
* or via PingAccess "Application" which provides authentication
## Credentials
via Traefik - will require Basic Auth : 
`Administrator / 2FederateM0re`
## Expected Output
```shell
 curl -sL https://myapp.ping.hml-lab.com/directory/v1/ | jq
{
  "vendorName": "Ping Identity Corporation",
  "vendorVersion": "Ping Identity Directory Server 11.1.0.0",
  "startupUUID": "9b8f39c4-fc3a-40cf-be52-e96c9df14302",
  "startTime": "20260816234032Z",
  "publicBaseDNs": [
    "dc=example,dc=com"
  ],
  "_links": {
    "schemas": {
      "href": "https://pingdirectory:1443/directory/v1/schemas"
    },
    "self": {
      "href": "https://pingdirectory:1443/directory/v1/"
    },
    "publicBaseDNs": [
      {
        "href": "https://pingdirectory:1443/directory/v1/dc=example,dc=com"
      }
    ]
  }
}

 curl -sL https://pd.ping.hml-lab.com/directory/v1/ | jq
{
  "id": "3d830034-f0f9-4c21-87c6-2048c0df725c",
  "code": "ACCESS_FAILED",
  "message": "Invalid credentials",
  "details": [
    {
      "code": "INVALID_REQUEST",
      "message": "Missing Authorization request header"
    }
  ]
}

 curl -sL -u "administrator:2FederateM0re"  https://pd.ping.hml-lab.com/directory/v1/ | jq
{
  "vendorName": "Ping Identity Corporation",
  "vendorVersion": "Ping Identity Directory Server 11.1.0.0",
  "startupUUID": "9b8f39c4-fc3a-40cf-be52-e96c9df14302",
  "startTime": "20260816234032Z",
  "publicBaseDNs": [
    "dc=example,dc=com"
  ],
  "_links": {
    "schemas": {
      "href": "https://pd.ping.hml-lab.com/directory/v1/schemas"
    },
    "self": {
      "href": "https://pd.ping.hml-lab.com/directory/v1/"
    },
    "publicBaseDNs": [
      {
        "href": "https://pd.ping.hml-lab.com/directory/v1/dc=example,dc=com"
      }
    ]
  }
}

```