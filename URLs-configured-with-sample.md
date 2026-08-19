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
# Service: PingDirectory - HTTP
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

# Service: PingDirectory - LDAPS
## URL
* ldaps://ping.hml-lab.com:636  (via Traefik LDAPS Router)

## Description
LDAPS Access to PD via Traefik LDAPS Router.
* Uses trusted Wildcard Cert 
> [!NOTE]
> no hostname required - any LDAPS (636) request reaching Traefik IP Address is forwarded to PingDirectory (1636)

## Credentials
`cn=administrator:2FederateM0re`
## Expected Output
```shell
curl -u "cn=administrator:2FederateM0re" ldaps://ping.hml-lab.com:636/dc=example,dc=com?hasSubordinates,objectClass?one?(objectClass=*)
DN: ou=people,dc=example,dc=com
        objectClass: top
        objectClass: organizationalUnit


DN: ou=Groups,dc=example,dc=com
        objectClass: top
        objectClass: organizationalUnit


DN: ou=consents,dc=example,dc=com
        objectClass: top
        objectClass: organizationalUnit


DN: ou=oauthClients,dc=example,dc=com
        objectClass: top
        objectClass: organizationalUnit


DN: ou=grants,dc=example,dc=com
        objectClass: top
        objectClass: organizationalUnit


DN: ou=sessions,dc=example,dc=com
        objectClass: top
        objectClass: organizationalUnit

```
# Service: PingDataConsole
## URL
* https://pdc.ping.hml-lab.com/ (direct via Traefik)
## Description
PingDataConsole UI for managing PingDirectory configuration
## Credentials
Should be pre-applied via Profile (application.yml.subst)[../blob/main/profiles/pingdataconsole/instance/webapps/console/WEB-INF/classes/application.yml.subst#L32-L35]

![PingDataConsole Signin](pd-login.png)

`ldaps://pingdirectory:1636 / Administrator / 2FederateM0re`
## Expected Output
[PingDirectory Admin Console](https://docs.pingidentity.com/pingdirectory/11.1/pingdirectory_server_administration_guide/_images/admin-console-show-all-config.png) 

# Service: PingAccess Admin - HTTPS
## URL
* https://pa-admin.ping.hml-lab.com/
* https://pa-admin.ping.hml-lab.com/pa-admin-api/v3/applications  (Admin API)


## Description
Connects via Traefik HTTPS (443) to PingAccess Admin Port "9000"
Provides PingAccess Admin Console or Admin API access

## Credentials

`Administrator / 2FederateM0re`
## Expected Output
Admin heartbeat:
```shell
curl -sL https://pa-admin.ping.hml-lab.com/pa/heartbeat.ping

{
    "template.version": "0.1.T",
    "cpu.load": 3.09 ,
    "total.jvm.memory": 515899392 ,
    "free.jvm.memory": 197895616 ,
    "used.jvm.memory": 318003776 ,
    "total.physical.system.memory": 7734947840 ,
    "total.free.physical.system.memory": 527097856 ,
    "total.used.physical.system.memory": 7207849984 ,
    "number.of.cpus": 4 ,
    "hostname": "pingaccess",
    "open.client.connections": 1 ,
    "number.of.applications": 3 ,
    "number.of.virtual.hosts": 3 ,
    "last.refresh.time": "2026-08-17T05:53:36.869Z"
```

Use curl to extract some details of the various Applications configured
```shell
curl -sL -u "administrator:2FederateM0re" -H "X-Xsrf-Header: PingAccess" https://pa-admin.ping.hml-lab.com/pa-admin-api/v3/applications | jq -r '["Name","Description", "ContextRoot", "Destination"], (.items [] |[ .name, .description, .contextRoot, .destination]) | @csv '
"Name","Description","ContextRoot","Destination"
"anything","","/anything","Site"
"pingdirectory_rest_api","","/directory/v1","Site"
"dump-secure","Test Token","/secure","Site"
```
# Service: PingAccess Engine
## URL
* https://pa.ping.hml-lab.com (direct via Traefik)
* https://myapp.ping.hml-lab.com/*  (via PingAccess)
## Description
Can connect either:
* using "pa" Host - only heartbeat is available
* using "myapp" host - then "Application configured in PA are available
* HTTPS "443" traffic redirect to "3000"
* Let's Encrypt wildcard Cert used
## Credentials
Depends on resource requested eg "/secure"
## Expected Output
```shell
curl -sL  https://pa.ping.hml-lab.com
<!DOCTYPE html>


<!-- template name: general.error.page.template.html -->
```
Engine Heartbeat
```shell
 curl -sL  https://pa.ping.hml-lab.com/pa/heartbeat.ping

{
    "template.version": "0.1.T",
    "cpu.load": 2.36 ,
    "total.jvm.memory": 515899392 ,
    "free.jvm.memory": 130678952 ,
    "used.jvm.memory": 385220440 ,
    "total.physical.system.memory": 7734947840 ,
    "total.free.physical.system.memory": 590995456 ,
    "total.used.physical.system.memory": 7143952384 ,
    "number.of.cpus": 4 ,
    "hostname": "pingaccess",
    "open.client.connections": 1 ,
    "number.of.applications": 3 ,
    "number.of.virtual.hosts": 3 ,
    "last.refresh.time": "2026-08-17T05:53:36.869Z"

```
Access any unsecured context (/anything )
```shell
 curl -sL https://myapp.ping.hml-lab.com/anything/somethingelse?withsomeparam | jq
{
  "host": {
    "hostname": "echo-server",
    "ip": "::ffff:172.19.0.2",
    "ips": []
  },
  "http": {
    "method": "GET",
    "baseUrl": "",
    "originalUrl": "/anything/somethingelse?withsomeparam",
    "protocol": "http"
  },
  "request": {
    "params": {
      "0": "/anything/somethingelse"
    },
    "query": {
      "withsomeparam": ""
    },
    "cookies": {},
    "body": {},
    "headers": {
      "host": "echo-server:80",
      "user-agent": "curl/8.18.0",
      "accept": "*/*",
      "x-forwarded-for": "192.168.20.141, 172.19.0.3",
      "x-forwarded-host": "myapp.ping.hml-lab.com",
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
Attempt to access "/secure" Application - requires Oauth - hence redirects to PF
```shell
curl -sL https://myapp.ping.hml-lab.com/secure/somethingelse?withsomeparam 
<!DOCTYPE html>
<html>
<head>
  <title>Click Provider Link</title>
  <meta charset="UTF-8">
  <link rel="shortcut icon" href="/pa/favicon.ico"/>
  <script type="text/javascript" nonce='ZdtWrljt7juEYmdy'>
    function navigate() {
        window.location = 'https:\/\/pf.ping.hml\-lab.com\/as\/authorization.oauth2?response_type=code\x26code_challenge=t4i9tTyUNIK\-PPfKymmNZByTP98S79SFzHWC2TNY9DA\x26code_challenge_method=S256\x26client_id=pingaccessAc\x26redirect_uri=https%3A%2F%2Fmyapp.ping.hml\-lab.com%2Fpa%2Foidc%2Fcb\x26state=eyJ6aXAiOiJERUYiLCJhbGciOiJkaXIiLCJlbmMiOiJBMTI4Q0JDLUhTMjU2Iiwia2lkIjoibW9wNjJTaXg5THltQW4yTlNjTE5zejhITlJsUEJTYlAydEhoaFRUQ1VpSSIsInN1ZmZpeCI6Ik5VcEluMC4xNzg3MDM0MTExIn0..Y3zTcbsiU11lbM7AxK3lbQ.5IjjjO1nasTD8b3qe3zpgpDf7W18K0IOA5_bSLrXgn7ejYk55I4ccnL1Y9wo3pLfyMmKv1HaUfmhy7nrWY0qfxGovvq4mox24bckWxm2WvI6dPoLxxiRq_zWcYVkYskpTblMrMdQ0ipuybCBvRySzPB6mBruZ2JsmlDKf7RQOzUFNaDPqs1TE6G55LdS99fW.g4jseg7h584j5QwSkAx40g\x26nonce=PVJviswQc8lX8CGhe4KR1qTQsL536dcHMCOWqWvLxK0\x26scope=openid%20address%20email%20phone%20profile\x26vnd_pi_requested_resource=https%3A%2F%2Fmyapp.ping.hml\-lab.com%2Fsecure%2Fsomethingelse%3Fwithsomeparam\x26vnd_pi_application_name=dump\-secure';
    }
    window.addEventListener('load', function () {
        navigate();
    });
  </script>
</head>
<body>
<noscript>
  <p>
    <strong>Note: </strong>Since your browser does not support JavaScript, you must click the Provider link to proceed.
  </p>
  <a href="https://pf.ping.hml-lab.com/as/authorization.oauth2?response_type=code&amp;code_challenge=t4i9tTyUNIK-PPfKymmNZByTP98S79SFzHWC2TNY9DA&amp;code_challenge_method=S256&amp;client_id=pingaccessAc&amp;redirect_uri=https%3A%2F%2Fmyapp.ping.hml-lab.com%2Fpa%2Foidc%2Fcb&amp;state=eyJ6aXAiOiJERUYiLCJhbGciOiJkaXIiLCJlbmMiOiJBMTI4Q0JDLUhTMjU2Iiwia2lkIjoibW9wNjJTaXg5THltQW4yTlNjTE5zejhITlJsUEJTYlAydEhoaFRUQ1VpSSIsInN1ZmZpeCI6Ik5VcEluMC4xNzg3MDM0MTExIn0..Y3zTcbsiU11lbM7AxK3lbQ.5IjjjO1nasTD8b3qe3zpgpDf7W18K0IOA5_bSLrXgn7ejYk55I4ccnL1Y9wo3pLfyMmKv1HaUfmhy7nrWY0qfxGovvq4mox24bckWxm2WvI6dPoLxxiRq_zWcYVkYskpTblMrMdQ0ipuybCBvRySzPB6mBruZ2JsmlDKf7RQOzUFNaDPqs1TE6G55LdS99fW.g4jseg7h584j5QwSkAx40g&amp;nonce=PVJviswQc8lX8CGhe4KR1qTQsL536dcHMCOWqWvLxK0&amp;scope=openid%20address%20email%20phone%20profile&amp;vnd_pi_requested_resource=https%3A%2F%2Fmyapp.ping.hml-lab.com%2Fsecure%2Fsomethingelse%3Fwithsomeparam&amp;vnd_pi_application_name=dump-secure">Provider</a>
</noscript>
</body>
```

# Service: PingFederate Admin 
## URL
* https://pf-admin.ping.hml-lab.com/
* https://pf-admin.ping.hml-lab.com/pf-admin-api/api-docs/ (PF Admin API Docs)

## Description
PingFederate Admin UI - or Admin API 
* HTTPS (443) rerouted to 9999 internally by Traefik
* Traefik terminated TLS - avoiding Self signed Cert issues

## Credentials
`Administrator / 2FederateM0re`
## Expected Output
### PingFederate Admin heartbeat : 
```shell
curl -sL https://pf-admin.ping.hml-lab.com/pf/heartbeat.ping
{"items":[{
      "cpu.load": "7.13",
      "total.jvm.memory": "532.677 MB",
      "free.jvm.memory": "128.759 MB",
      "used.jvm.memory": "403.918 MB",
      "total.physical.system.memory": "7.735 GB",
      "total.free.physical.system.memory": "480.367 MB",
      "total.used.physical.system.memory": "7.255 GB",
      "number.of.cpus": "4",
      "response.statistics.count": "0",
      "response.statistics.window.seconds": "300",
      "response.time.statistics.90.percentile": "0.0",
      "response.time.statistics.max": "0.0",
      "response.time.statistics.mean": "0.0",
      "response.time.statistics.min": "0.0",
      "response.concurrency.statistics.90.percentile": "0.0",
      "response.concurrency.statistics.max": "0.0",

```
### PingFederate Admin API
```shell
curl -sL -u "Administrator:2FederateM0re" 'https://pf-admin.ping.hml-lab.com/pf-admin-api/v1/administrativeAccounts'  -H 'accept: application/json' -H 'X-XSRF-Header: PingFederate' | jq
{
  "items": [
    {
      "username": "Administrator",
      "encryptedPassword": "OBF:JWE:eyJhbGciOiJkaXIiLCJlbmMiOiJBMTI4Q0JDLUhTMjU2Iiwia2lkIjoiRW1JY1UxOVdueSIsInZlcnNpb24iOiIxMy4xLjEuMCJ9..4ciH7EL1QOjIJQvbCmuO4g.In7qam1ebD4S6q2bU5j_DcPS9XFvLV44s0EOc4ozjJrLzcdsh_1af5bYhP3EjZXh_k-IK4wEHH9xQuJzdt4WRA.soGEYkV_WeH4qMYgIX4j9Q",
      "description": "Initial administrator user.",
      "auditor": false,
      "active": true,
      "roles": [
        "DATA_COLLECTION_ADMINISTRATOR",
        "ADMINISTRATOR",
        "USER_ADMINISTRATOR",
        "CRYPTO_ADMINISTRATOR",
        "EXPRESSION_ADMINISTRATOR"
      ]
    }
  ]
}
```


# Service: PingFederate Engine
## URL
* https://pf.ping.hml-lab.com/  (direct via Traefik)

## Description
Idp Initiated SAML SSO connection to Echo Server Service
## Credentials
Uses included HTML Form Adapter via PD as PCV - so can use any "user.0" - "user.4" account with password "2FederateM0re"

## Expected Output
```shell
Suggest using browser to :
https://pf.ping.hml-lab.com/idp/startSSO.ping?PartnerSpId=https%3A%2F%2Fecho.ping.hml-lab.com

And either SAML Trace or decode the resultant SAML Token included in the response from the echo-server.

```