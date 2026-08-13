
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
