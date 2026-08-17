# PingIdentity DEVOPS Details

## Operating Pattern
All of the 3 Ping Identity Products have been deployed using a common Operating Pattern:

* All Products make use of Local Directory bind-mounted into "/opt/in" in the deployed Product Container to provide a "Profile" with initial configuration. (https://developer.pingidentity.com/devops/how-to/containerAnatomy.html#devops-mount-as-a-docker-volume)
    * In the case of PingFederate - this local profile also provides [OAuthPlayground](../tree/main/profiles/pingfederate/instance/server/default/deploy).
* The deployment makes extensive use of Environment Variables provided either in the Global [".env"](../blob/main/.env) file or via Service definition in the Docker Compose.yaml   
* All products persist their configuration via a mount of a Docker Volume into the container "/opt/out".  This will ensure that any manual configuration changes made after initial deployment will be persisted through container restarts or re-deployments.
    * If you want to revert a "broken" set-up to the original state - stop the stack - and delete the associated Docker Volume for the Product - thereby ensuring the complete profile is apply on re-deployment.    
* Each Docker Compose Ping Service includes labels to Dynamically configure the Traefik Routers and Service via "labels" included in the docker compose file provided. 
    * The Traefik Routers / Services are only bound once the backend services has successfully started.
* Each Ping Identity Service is configured with default logging to STDOUT - which is then captured in the Docker logs. 
    * This provides deployment logging of the HOOK Scripts processing via the `docker logs ` command     

