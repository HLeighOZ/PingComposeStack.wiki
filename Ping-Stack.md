# PingIdentity DEVOPS Details

## Operating Pattern
All of the 3 Ping Identity Products have been deployed using a common Operating Pattern:

* All Products make use of Local Directory bind-mounted into "/opt/in" in the deployed Product Container to provide a "Profile" with initial configuration. (https://developer.pingidentity.com/devops/how-to/containerAnatomy.html#devops-mount-as-a-docker-volume)
    * In the case of PingFederate - this local profile also provides [OAuthPlayground](../tree/main/profiles/pingfederate/instance/server/default/deploy).
* The deployment makes extensive use of Environment Variables provided either in the Global [".env"](../blob/main/.env) file or via Service definition in the ["Docker Compose.yaml](../blob/main/docker-compose.yaml) 
    * The ".env" file is referenced via the "env_file" setting for each Ping Service in the docker compose.yaml  
* PingIdentity DEVOPS Credentials are provided via the [devops-creds.env](../blob/main/ping/devops-crds.env) environment file referenced in each Compose Service.  
    * This file will require editing to include your DEVOPS Credentials that would be emailed to you after registration [Devops Registration](https://developer.pingidentity.com/devops/how-to/devopsRegistration.html)
    * These credentials are only used to retrieve a license from the DEVOPS License Service - so if your container fail to start due to inability to obtain a license - validate the "devops-crds.env" content.
    * If you would prefer to make use of an existing license - please review [Mount Existing License](https://developer.pingidentity.com/devops/how-to/existingLicense.html)
* All products persist their configuration via a mount of a Docker Volume into the container "/opt/out".  This will ensure that any manual configuration changes made after initial deployment will be persisted through container restarts or re-deployments.
    * If you want to revert a "broken" set-up to the original state - stop the stack - and delete the associated Docker Volume for the Product - thereby ensuring the Docker Volume is recreated - and the complete profile is apply on re-deployment.    
* Each Docker Compose Ping Service includes labels to Dynamically configure the Traefik Routers and Service via "labels" included in the docker compose file provided. 
    * The Traefik Routers / Services are only bound once the backend services has successfully started.
* Each Ping Identity Service is configured with default logging to STDOUT - which is then captured in the Docker logs. 
    * This provides deployment logging of the HOOK Scripts processing via the `docker logs ` command     
* Default "administrator" pre configured with "2FederateM0re" password on all 3 x Ping Services

 # Product Specifics
 ## PingDirectory
 * Both HTTPS (1443) and LDAP (1389) Exposed via Traefik on 443 / 1636
 * No Console UI - use [PingDataConsole](#PingDataConsole)
 * Sample 1000 users ("autogen.user.X") created in the ["ou-autogen,ou=people,dc=example,dc=com"](../blob/main/profiles/pingdirectory/pd.profile/ldif/userRoot/11-autogen-users.template.subst) Context - all with password "2FederateM0re" - controlled via "MAKELDIF_USERS" env var
 * 5 x [additional users](../blob/main/profiles/pingdirectory/pd.profile/ldif/userRoot/10-users.ldif) (user.0 - 4) are created in the "ou=People,dc=example,dc=com" context - also with default password "2FederateM0re"
 * The same LDIF File in the Profile creates 3 x PingFederate Admin accounts that can be used when the PingFederate is configured to perform [LDAP Authentication for the Admin Console] (https://docs.pingidentity.com/pingfederate/13.1/developers_reference_guide/pf_enable_ldap_authen.html)
    * This will require updating the PingFederate configuration via the "PF_RUN_PF_CONSOLE_AUTHENTICATION" environment variable being set to "LDAP" and the appropriate "PF_LDAP_XXX" Env Vars as per the example [ENV-CONFIG Profile](https://github.com/pingidentity/pingidentity-server-profiles/blob/master/baseline/pingfederate-env-config/env_vars#L55-L66)
    * 6 x [PD Groups](../blob/main/profiles/pingdirectory/pd.profile/ldif/userRoot/20-groups.ldif#L13-L50) are provided in the PingDirectory Profile that can then be mapped to the PingFederate Administrator Roles
 * 14 x [OAuth Clients](../blob/main/baseline/pingdirectory/pd.profile/ldif/userRoot/30-OAuthClients.ldif) for Ping Federate created in the "ou=oauthClient,dc=example,dc=com"
 * The PingDirectory Profile includes "dsconfig" setup for:
    * [pingfederate Service Account](../blob/main/profiles/pingdirectory/pd.profile/dsconfig/10-root-dns.dsconfig#L27-L39) 
    * Indexes for Ping Federate [Access Grants & OAuth Clients](../tree/main/profiles/pingdirectory/pd.profile/dsconfig) as well as Plugins for deleting Idle and Expired Sessions 


 * Deployment results in the following `Status` details :
 ```shell
 
          --- Connection Handlers ---
Address:Port : Protocol : State    : Name
-------------:----------:----------:-------------------------
0.0.0.0:1389 : LDAP     : Enabled  : LDAP Connection Handler
0.0.0.0:1443 : HTTPS    : Enabled  : HTTPS Connection Handler
0.0.0.0:1636 : LDAPS    : Enabled  : LDAPS Connection Handler
0.0.0.0:1689 : JMX      : Disabled : JMX Connection Handler
0.0.0.0:8080 : HTTP     : Disabled : HTTP Connection Handler

          --- Data Sources ---
Base DN:     dc=example,dc=com
Backend ID:  userRoot
Entries:     1039
Replication: Disabled

          --- Active HTTP Extensions ---
Extension Name              : Base Extension URL
----------------------------:-------------------------------------------------------
Available or Degraded State : https://pingdirectory:1443/available-or-degraded-state
Available State             : https://pingdirectory:1443/available-state
Configuration               : https://pingdirectory:1443/config/*
Consent                     : https://pingdirectory:1443/consent/v1/*
Delegated Admin             : https://pingdirectory:1443/dadmin/v2/*
Directory REST API          : https://pingdirectory:1443/directory/v1/*
Instance Root File          : https://pingdirectory:1443/instance-root/*
SCIM2                       : https://pingdirectory:1443/scim/v2/*
 ```
 ## PingDataConsole
 * Exposed as "https://pdc.<DNS_DOMAIN>:443"> 
 * Uses bind-mounted "baseline" profile to provide default LDAPS Server and User name 
    * `ldaps://pingdirectory:1636  "administrator / 2FederateM0re" 
 * Runs in default "Advanced" Mode

 ## PingFederate

Majority of PingFederate Configuraiton provided via custom ["data.json.subst"](../blob/main/profiles/pingfederate/instance/bulk-config/data.json.subst) included in the Profile as a starting point
* Configured with PingDirectory DataStore and LDAP PCV
* Configured with HTML Form IDP Adapter - using PingDirectory PCV
* OAuth Clients stored externally in PingDirectory - together with OAuth Grants [Service-point.conf](../blob/main/profiles/pingfederate/instance/server/default/conf/service-points.conf)
* Dummy SP Connection configured with SAML SSO to "Echo-server" 
* PingFederate Admin - Waits for "pingdirectory" Service to start before deploying
* PingFederate Engine - waits for PingFederate Admin
    * PF Engine is replicated - resulting in two instances of the PF Engine container being instantiated
* Uses default "DNS_PING" for Ping Federate node discovery - resoling members to DNS response for both "pingfederate-admin" and "pingfederate" services using built in Docker DNS Resolution.  Results in a 3 node cluster. Controlled via default [jgroups.properties.subst.default](https://github.com/pingidentity/pingidentity-docker-builds/blob/e74423a6bf2fadfd8c3dc901cc9133c923583765/pingfederate/opt/staging/instance/bin/jgroups.properties.subst.default#L20-L21) included in default PingFederate Image
* PingFederate Admin Console configured internally on Port 9999 - exposed via Traefik https Service definition for "pf-admin.<DNS_DOMAIN>
* PingFederate Engine is configured on port 9031 internally - but exposed via Traefik https router for "pf.<DNS_DOMNAIN>"

## PingAccess

* Deployed in STANDALONE mode - both Admin and Engine in one container instance
* PA Admin exposed by Traefik https via "pa-admin.<DNS_DOMAIN>" routed to https:9000 internally
* PA Engine exposed by Traefik https via "pa.<DNS_DOMAIN>" routed to https:3000 internally
* Our generic application "APP_PUBLIC_HOSTNAME" is exposed via Traefik via https Router to https:3000 PA Engine
* PA Configured to provide access to the following Virtual Hosts:
    * NOTE: The Port PA "Listens" on is the receiving port that Traefik receives the request on - which is then included in the "X-forwarded-port" Header passed to PA Engine.
    * "myapp.<DNS_DOMAIN>:443" - as forwarded from Traefik https router
    * "pf.<DNS_DOMAIN>:443
* 3 x "Applications" defined in PA Profile via [start-up-deployer/data.json.subst](../blob/main/profiles/pingaccess/instance/data/start-up-deployer/data.json.subst)
    * "anything" : forwards requests to "/anything" Context Root to Echo-server:80 - no authentication
    * "dump-secure" : forwards requests "/secure" Context Root to Echo-server:80 - with OAuth Token from PingFederate using PD for Authentication.
    * "pingdirectory_rest_api" : forwards requests to "/directory/v1" to PingDirectory:1443 with PA Provided Basic Auth.

## Echo-Server
This simple [HTTP Service container](https://hub.docker.com/r/ealen/echo-server) just replicates the content of the incoming request into it's response.

* Can be used to debug the PA content in the request forwarded or Traefik Headers being added to a request.
* Configure both as the "catch-all" for Traefik requests for which it does not have a registered hostname
    * and specifically as "echo.<DNS_DOMAIN>"
* Only HTTP Provided - Traefik and Ping Access will both forward https to http internally.

