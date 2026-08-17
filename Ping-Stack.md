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
 * Both HTTP (1443) and LDAP (1389) Exposed via Traefik on 443 / 1636
 * No Console UI - use PingDataConsole
 * Sample 1000 users ("autogen.user.X") created in the ["ou-autogen,ou=people,dc=example,dc=com"](../blob/main/profiles/pingdirectory/pd.profile/ldif/userRoot/11-autogen-users.template.subst) Context - all with password "2FederateM0re" - controlled via "MAKELDIF_USERS" env var
 * 5 x [additional users](../blob/main/profiles/pingdirectory/pd.profile/ldif/userRoot/10-users.ldif) (user.0 - 4) are created in the "ou=People,dc=example,dc=com" context - also with default password "2FederateM0re"
 * The same LDIF File in the Profile creates 3 x PingFederate Admin accounts that can be used when the PingFederate is configured to perform [LDAP Authentication for the Admin Console] (https://docs.pingidentity.com/pingfederate/13.1/developers_reference_guide/pf_enable_ldap_authen.html)
    * This will require updating the PingFederate configuration via the "PF_RUN_PF_CONSOLE_AUTHENTICATION" environment variable being set to "LDAP" and the appropriate "PF_LDAP_XXX" Env Vars as per the example [ENV-CONFIG Profile](https://github.com/pingidentity/pingidentity-server-profiles/blob/master/baseline/pingfederate-env-config/env_vars#L55-L66)
 * 14 x [OAuth Clients](../blob/master/baseline/pingdirectory/pd.profile/ldif/userRoot/30-OAuthClients.ldif) for Ping Federate created in the "ou=oauthClient,dc=example,dc=com"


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

