# Traefik Setup

Our Traefik Docker deployment is configured using a couple of Docker host based config files - and the "labels" added to each of the Docker Compose Stack Services that are deployed.

The Docker Host provided config is then mounted into the Traefik container via "volumes" mounts in the Docker Compose Service defintion for Traefik.

## References:

*   [Traefik Labs Documentation:](https://doc.traefik.io/traefik/setup/docker/)

# Dashboard Authentication
Our deployment uses an environment variable "TRAEFIK_DASHBOARD_CREDENTIALS" to provide the user name and password used to authenticate via Basic Auth to the Traefik Dashboard.

To set your required username and password - the "htpasswd" tool is used hash the credentials
```shell
$ > echo $(htpasswd -nbB admin 2FederateM0re) | sed -e s/\\$/\\$\\$/g'

``` 
This output is then included in the Global ".env" file for inclusion in the Compose deployment.

# ./traefik/traefik.yml

This is the base config file used to configure the listeners for the Traefik - and Certificate Resolver to be used to obtain a trusted signed Certificate via ACME.

In addition - it configures the Traefik Dashboard and Docker integration for the "dynamic" configuration of services and endpoints

### TO-DO: Update email address and caServer URL in the ".env" file as these have been removed from static yml configuration to ease deployment variables

I have included both the "staging" and "Production"  URL's for Let's Encrypt - suggest using the "staging" URL on first deployment to ensure DNS Challenge works ok - before moving to PROD URL

```javascript
global:
  checkNewVersion: false
  sendAnonymousUsage: false
log: 
  level: DEBUG
  format: common
accessLog:
  filePath: /var/log/traefik/access.json
  format: json
  fields:
    # Keep all the fields by default
    defaultMode: keep
    headers:
      # Keep all the headers by default
      defaultMode: keep

  
api:
  dashboard: true
  debug: true
entryPoints:
  http:
    address: ":80"
    http:
      redirections:
        entryPoint:
          to: https
          scheme: https
  https:
    address: ":443"
  ldaps:
    address: ":636"
serversTransport:
  insecureSkipVerify: true
providers:
  docker:
    endpoint: "unix:///var/run/docker.sock"
    exposedByDefault: false
 
certificatesResolvers:
  cloudflare:
    acme:
        # Provided from ENV VAR via .env file
      # email: <YOUR_EMAIL_HERE>
      storage: acme.json
      #   # Provided from ENV VAR via ".env" file
     # caServer: https://acme-v02.api.letsencrypt.org/directory # prod (default)
     #  caServer: https://acme-staging-v02.api.letsencrypt.org/directory # staging
      dnsChallenge:
        provider: cloudflare
        disablePropagationCheck: true # uncomment this if you have issues pulling certificates through cloudflare, By setting this flag to true disables the need to wait for the propagation of the TXT record to all authoritative name servers.
        delayBeforeCheck: 60s # uncomment along with disablePropagationCheck if needed to ensure the TXT record is ready before verification is attempted 
        resolvers:
          - "1.1.1.1:53"
          - "1.0.0.1:53"
```

# ./traefik/cf\_api\_token.txt

This is the file used to provide the API Token for the Cloudflare DNS Provider so that ACME scripts via Let Encrypt can complete the DNS-01 Challenge to validate domain ownership.

Will just contain the API Token String provided when you setup the DNS Provider access token on your DNS Hosting service  
eg For Cloudflare:

*   [Cloudflare](https://developers.cloudflare.com/fundamentals/api/get-started/create-token/)
*   [lego](https://go-acme.github.io/lego/dns/cloudflare/#api-tokens)

For other other DNS Providers - check on the file / env var requirements: [DNS Providers](https://go-acme.github.io/lego/dns/index.html)  
Note that most DNS Providers can make use of Env Vars to provide an API Key or token credentials - and these can be provided via mounted file with a "\_FILE" suffix


# ./traefik/acme.json
This is the file that Traefik will store the Let Encrypt generated wildcard certificate into.  This file needs to be empty when Traefik is started - with specific permissions set.

```
touch acme.json
chmod 600 acme.json
```
As this file is mounted into the traefik container as read-writeable - it provides the ability for local verification of the certificate generation

**NOTE:** When you change the "caServer" from "staging" to "Prod" Let's Encrypt servers - you will need to stop Traefik container - and empty this file so that existing certificate contained is not simply re-used - emptying the file force the Traefik to re-generate the required certificate.

## Setup Verification

### http Routers

```
 curl https://traefik.ping.hml-lab.com/api/http/routers -u admin:2FederateM0re | jq -c '.[] | {name: .name, entryPoint: .entryPoints,  Host: .rule}' 
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
100   3861 100   3861   0      0 190.8k      0                              0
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