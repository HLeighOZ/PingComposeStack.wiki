Welcome to the PingComposeStack wiki!

# Introduction
The idea behind this lab note is to provide some guidance on setting up a Docker Compose Stack including 3 x Ping Identity Products:
* Ping Federate
* Ping Directory
* Ping Access

Included in the stack is a deployment of Traefik - that will be be used for two purposes: 
* Provide Reverse Proxy for 3 x Ping Products - and LDAPS Passthrough to LDAP using Trusted WildCard Certificate
* Provide a single Trusted wild card Certificate for Web and LDAP Access via Let Encrypt 
* Traefik to be configured with Docker Dynamic Discovery - making use of “labels” provided on each backend Ping Service

# What do I use it for ?
As this solution includes:
*  A general Reverse Proxy (Traefik) - concepts that are used in Kubernetes for Ingress and Gateway API apply to both platforms.
*  A Ping Access secured Gateway for controlling access to Web Applications and API's via standard OAuth Token and Web Sessions for SSO
*  Ping Federate - provides federation and identity bridge for user authentication and standard based SSO
*  Ping Directory - LDAP Directory used to provide Identity authorisation source - as well as configured as external data store for Ping Federate OAuth Client, Grants and Persistent Sessions

So - if you're starting out - looking for a simple - preconfigure LAB to explore these Identity technologies - or looking to setup a POC Platform for investigation into specific setup scenario with Ping Identity Products.
In addition - as this is deployed using Ping's DEVOPS techniques - it can be used as a platform for learning and testing DEVOPS deployment scenario.

# Key DNS Requirement:
For this solution to work - you will need to own a valid domain - I use the Free Cloudflare account plan with a minimal annual DNS Registration fee. (around $10 USD / year)
This is required for the Lets Encrypt ACME Wild Card Certificate generation by the Traefik implementation - and also provides a internally resolvable range of service names.

**NOTE:** While my Domain is registered with Cloudflare - it is only used for the DNS-01 Challenge to obtain the Trusted Let's Encrypt Certificate.  All network traffic - and even the HomeLAB "local" DNS Service registration is accomplished locally - with no additional Firewall ports or Port Forwarding required to be configured. Traffic is all local to my HomeLAB.

For example: my registered Domain is "hml-lab.com" - for this lab - I used a "ping.hml-lab.com" subdomain for all the services.
My HomeLab Router (OpenWRT) is configured to resolve all "*.ping.hml-lab.com" names to the Docker VM - and the Traefik Service then handles the routing.


# Platform

I used an Ubuntu Server 2026.04 LTS VM running on a VMWare on my Windows Laptop.
* 8GB RAM
* 300 GB VDisk
* 4 CPU
* Network : Used a "Bridged" Custom Network - connected  to Physical LAN port on Laptop - this permits routing of traffic from my home LAN directly to VM. Configured with Static DHCP Assignment based on Mac Address via Home Router.

## Network
* Defined static DHCP Assignment for the Ubuntu VM on my home router
* On my [Open WRT based Router](https://openwrt.org/docs/guide-user/base-system/dhcp_configuration#selective_dns_forwarding) - I was able to configure "wildcard" subdomain Domain routing for a subdomain on my Owned DNS Domain 
    * Similar can be achieved using [Pi Hole service](https://dev.to/makewithyoshi/pi-hole-v6-setting-up-wildcard-domains-3pbe) if deployed in your HomeLab
    * This will then have all traffic for my "ping.hml-lab.com" subdomain to be forwarded to the VM hosting the Traefik Proxy and the rest of the "stack"




# Architectural Overview


```mermaid
%%{init: {"flowchart": {"wrappingWidth": 9999}}}%%
graph TD
    Clients["🌐 &lt;br/&gt;<b>Browsers / Client tools</br> "]
    traefik["<b><u>traefik</b></u>&lt;br/&gt;⚓ Ports: http:80:80,&lt;br/&gt; https:443:443,&lt;br/&gt;ldaps 636:636&lt;br/&gt;📦 Image: traefik:v3.7.10&lt;br/&gt;🌐 traefik.ping.hml-lab.com:80,443&lt;br/&gt;"]
    pingdirectory["<b><u>pingdirectory</b></u>&lt;br/&gt;⚓ Ports: 1443, 1389, 1636&lt;br/&gt; ⚙️ Single Instance &lt;br/&gt;🌐 pd.ping.hml-lab.com"]
    pingdataconsole["<b><u>pingdataconsole</b></u>&lt;br/&gt;⚓ Ports: 1443 &lt;br/&gt; 🌐 pdc.ping.hml-lab.com&lt;br/&gt;"]
    pingaccess["<b><u>pingaccess</b></u>&lt;br/&gt;⚙️ Standalone&lt;br/&gt;⚓ Ports: 3000, 9000&lt;br/&gt;🌐 pa.ping.hml-lab.com"]
    pingfederate-admin["<b><u>pingfederate-admin</b></u>&lt;br/&gt;⚙️ Clustered Console</br>⚓ Ports: 9999&lt;br/&gt;🌐 Networks: proxy"]
    pingfederate["<b><u>pingfederate</b></u>&lt;br/&gt;⚙️ Replicated Engine x 2&lt;br/&gt;⚓ Ports: 9031&lt;br/&gt;🌐 Networks: proxy"]
    echo-server["<b><u>echo-server</b></u>&lt;br/&gt;📦 Image: ealen/echo-server:0.9.2&lt;br/&gt;⚓ Ports: 80 &lt;br/&gt;🌐 Networks: proxy"]


    %% Styling for different connection types
    classDef external fill:#ffcccc,color:black,stroke:#ff6666,stroke-width:2px;
    classDef healthcheck fill:#ccffcc,color:black,stroke:#66ff66,stroke-width:2px;
    classDef logging fill:#cceeff,color:black,stroke:#6699ff,stroke-width:2px;
    traefik --> |pdc.ping.hml-lab.com|pingdataconsole
    traefik -->|pa.ping.hml-lab.com&lt;br/&gt;| pingaccess 
    traefik ---> |pf-admin.ping.hml-lab.com|pingfederate-admin
    traefik --> |pd.ping.hml-lab.com|pingdirectory
    traefik --> |pf.ping.hml-lab.com|pingfederate
    Clients --> |echo.ping.hml-lab.com| echo-server
    Clients ---> |*.ping.hml-lab.com|traefik
    pingaccess ---> |<b>Sites: anything</b>|echo-server
    pingaccess ---> |<b>Token Provider:</b></br>pingfederate-admin:9999|pingfederate-admin
    pingaccess ---> |<b>Proxied Token Provider:<b>&lt;br/&gt;pf.ping.hml-lab.com:443 ➡️ pingfederate:9031|pingfederate
    pingfederate -->|<b>DataStore:</b>&lt;br/&gt;OauthClients&lt;br/&gt;User Auth| pingdirectory
```

<div style="overflow-x: auto;">

| Client DNS Host   |  Stack internal Service  | Ports⠀⠀⠀⠀⠀⠀⠀   | Description     |  Sample URL |
| ----------------- | ------------------------ |  -------- | ---------------| ------------ |
| traefik.<DNS_DOMAIN> | traefik               | 80, 443 | Traefik Dashboard and API |  (https://traefik.ping.hml-lab.com/dashboard/)  |
| pd.<DNS_DOMAIN>      | traefik:443, <br/> pingdirectory:1389    | 443, <br/> 1636-> 1389 | PD Admin API via HTTPS <br/> LDAPS Terminated at Traefik, uses LDAP between traefik and PD  | (https://pd.ping.hml-lab.com/directory/v1/)  |   
| pdc.<DNS_DOMAIN>     | pingdataconsole       | 443 -> 1443 | Ping Data Console for managing PingDirectory instance | (https://pdc.ping.hml-lab.com/console/signin) | 
| pa-admin.<DNS_DOMAIN>| pingaccess            | 443 -> 9000 | Ping Access Admin UI | (https://pa-admin.ping.hml-lab.com/)|
| pa.<DNS_DOMAIN>      | pingaccess            | 443 -> 3000 | Ping Access Engine | (https://pa.ping.hml-lab.com/pa/heartbeat.ping) |
| <APP_PUBLIC_HOSTNAME> | pingaccess <br/> echo_server | 443 -> 80 | Used as HTTP Dumper for Requests via Ping Access |  (https://myapp.ping.hml-lab.com/anything/get) <br/> (https://myapp.ping.hml-lab.com/secure/something) - requires Oauth Token |
| pf-admin.<DNS_DOMAIN> | pingfederate-admin | 443 -> 9999 | Ping Federate Admin Console UI and Admin API | (https://pf-admin.ping.hml-lab.com/pf-admin-api/api-docs/) <br/> (https://pf-admin.ping.hml-lab.com/pf/heartbeat.ping) |
| pf.<DNS_DOMAIN> | pingfederate | 443 -> 9031 | Ping Federate Engine | (https://pf.ping.hml-lab.com/pf/heartbeat.ping)|



</div>



# **References:**

**YouTube :**

*   [**Traefik 3 and FREE Wildcard Certificates with Docker**](https://technotim.com/posts/traefik-3-docker-certificates/#cloudflare-api-token-secret)
*   [**Simple HTTPs for Docker**](https://www.youtube.com/watch?v=-hfejNXqOzA) **\-** [**BoilerPlates**](https://github.com/ChristianLempa/boilerplates) **\-** [**Templates**](https://github.com/ChristianLempa/boilerplates-library/tree/main/compose/traefik)

**Traefik Documentation**

*   [**Docker Setup**](https://doc.traefik.io/traefik/setup/docker/)

**Let's Encrypt**

*   [**How it works**](https://letsencrypt.org/how-it-works/)
*   [**lego DNS Providers**](https://github.com/go-acme/lego#dns-providers)