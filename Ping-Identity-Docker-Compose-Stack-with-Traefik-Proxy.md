Welcome to the PingComposeStack wiki!

```

%%{init: {"flowchart": {"wrappingWidth": 9999}}}%%  
graph TD  
Clients\["🌐 \<br/>**Browsers / Client tools**  
**"\]**  
**traefik\["traefik\<br/>⚓ Ports: http:80:80,\<br/> https:443:443,\<br/>ldaps 636:636\<br/>📦 Image: traefik:v3.7.10\<br/>🌐 traefik.ping.hml-lab.com:80,443\<br/>"\]**  
**pingdirectory\["pingdirectory\<br/>⚓ Ports: 1443, 1389, 1636\<br/> ⚙️ Single Instance \<br/>🌐 pd.ping.hml-lab.com"\]**  
**pingdataconsole\["pingdataconsole\<br/>⚓ Ports: 1443 \<br/> 🌐 pdc.ping.hml-lab.com\<br/>"\]**  
**pingaccess\["pingaccess\<br/>⚙️ Standalone\<br/>⚓ Ports: 3000, 9000\<br/>🌐 pa.ping.hml-lab.com"\]**  
**pingfederate-admin\["pingfederate-admin\<br/>⚙️ Clustered Console**  
**⚓ Ports: 9999\<br/>🌐 Networks: proxy"\]**  
**pingfederate\["pingfederate\<br/>⚙️ Replicated Engine x 2\<br/>⚓ Ports: 9031\<br/>🌐 Networks: proxy"\]**  
**echo-server\["echo-server\<br/>📦 Image: ealen/echo-server:0.9.2\<br/>⚓ Ports: 80 \<br/>🌐 Networks: proxy"\]**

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

# **References:**

**YouTube :**

*   [**Traefik 3 and FREE Wildcard Certificates with Docker**](https://technotim.com/posts/traefik-3-docker-certificates/#cloudflare-api-token-secret)
*   [**Simple HTTPs for Docker**](https://www.youtube.com/watch?v=-hfejNXqOzA) **\-** [**BoilerPlates**](https://github.com/ChristianLempa/boilerplates) **\-** [**Templates**](https://github.com/ChristianLempa/boilerplates-library/tree/main/compose/traefik)

**Traefik Documentation**

*   [**Docker Setup**](https://doc.traefik.io/traefik/setup/docker/)

**Let's Encrypt**

*   [**How it works**](https://letsencrypt.org/how-it-works/)
*   [**lego DNS Providers**](https://github.com/go-acme/lego#dns-providers)