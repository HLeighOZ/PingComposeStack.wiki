![Complete Ping Identity Docker Compose Stack](Docker-compose-stack-Ping.png)

# Introduction
The idea behind this repo and wiki is to provide some guidance on setting up a Docker Compose Stack including 3 x Ping Identity Products:
* Ping Federate
* Ping Directory
* Ping Access

Included in the stack is a deployment of Traefik - that with all of the "backends" configured to provide some sample configurations: 
* Provide Reverse Proxy for 3 x Ping Products - and LDAPS Passthrough to LDAP using Trusted WildCard Certificate
* Provide a single Trusted wild card Certificate for Web and LDAP Access via Let Encrypt 
* Traefik to be configured with Docker Dynamic Discovery - making use of “labels” provided on each backend Ping Service
* Ping Access configured with 3 x "Applications":
   * "anything" - an unsecured "Application" that simply forwards to the backend "HTTP Echo" service that response with the Request - including headers
   * "secure" - an OAuth secured Application that hands off to PingFederate for authentication and Token Providing
   * "PingDirectory REST API" - which Ping Access provides Authentication credentials when forwarding to the Site on the PingDirectory container


# What do I use it for ?
As this solution includes:
*  A general Reverse Proxy (Traefik) - concepts that are used in Kubernetes for Ingress and Gateway API apply to both platforms.
*  A Ping Access secured Gateway for controlling access to Web Applications and API's via standard OAuth Token and Web Sessions for SSO
*  Ping Federate - provides federation and identity bridge with Oauth for user authentication and standard based SSO. 
    *  The PingFederate deployment includes the [OauthPlayground v6.0](https://docs.pingidentity.com/pingfederate/13.1/developers_reference_guide/pf_oauth_playground.html) in the profile.
*  Ping Directory - LDAP Directory used to provide Identity authorisation source - as well as configured as external data store for Ping Federate OAuth Client, Grants and Persistent Sessions

So - if you're starting out - looking for a simple - preconfigured LAB to explore these Identity technologies - or looking to setup a POC Platform for investigation into specific setup scenario with Ping Identity Products.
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




# **References:**

**YouTube :**

*   [**Traefik 3 and FREE Wildcard Certificates with Docker**](https://technotim.com/posts/traefik-3-docker-certificates/#cloudflare-api-token-secret)
*   [**Simple HTTPs for Docker**](https://www.youtube.com/watch?v=-hfejNXqOzA) **\-** [**BoilerPlates**](https://github.com/ChristianLempa/boilerplates) **\-** [**Templates**](https://github.com/ChristianLempa/boilerplates-library/tree/main/compose/traefik)

**Traefik Documentation**

*   [**Docker Setup**](https://doc.traefik.io/traefik/setup/docker/)

**Let's Encrypt**

*   [**How it works**](https://letsencrypt.org/how-it-works/)
*   [**lego DNS Providers**](https://github.com/go-acme/lego#dns-providers)

**Ping DEVOPS Images and Profiles**

*    [**Ping DevOps**](https://developer.pingidentity.com/devops/devops-landing-page.html)
*    [**GitHub - Product Baseline Profiles**](https://github.com/pingidentity/pingidentity-server-profiles/tree/master/baseline)
*    [**GitHub - Product Images**](https://github.com/pingidentity/pingidentity-docker-builds)
