# Attack Categories

The plugin tracks 35 attack categories organized into two groups: the original 20 (categories 1-20) and 15 additional categories added in March 2026 (categories 21-35).

Each category maps to one or more finding families and has an associated rule class typically used for blocking.

---

## Finding Families

Findings from analysis map to these 16 broader families for grouping and reporting:

| Family | Covers | Source Level |
|--------|--------|-------------|
| Transport security | TLS version floor, cipher strength, HSTS | L1, L3 |
| Headers | Security response headers (CSP, X-Frame, etc.) | L1, L3 |
| Request filtering | Block rules for categories 1-35 | L1, L2 |
| Path exposure | Leaked config, source, backup files | L1, L2 |
| Scanner detection | Known scanner UA fingerprints | L2 |
| Brute-force detection | Auth endpoint hammering, rate spikes | L2 |
| Enumeration behavior | User enum, directory listing, info endpoints | L2 |
| IoC matches | Known-bad IPs, paths, UAs from threat feeds | L2 |
| Device exploitation | IoT/router/appliance probes (categories 21, 26, 32) | L2 |
| Proxy safety | Forwarded headers, upstream trust | L1 |
| Logging gaps | Missing access/error logs, log rotation | L1 |
| Rate control | Missing or misconfigured rate limiting | L1, L2 |
| Include hierarchy | Circular, missing, or duplicated includes | L1 |
| Location precedence | Regex ordering, shadowed locations | L1 |
| Stale control cleanup | Obsolete directives, deprecated modules | L1 |
| Exception hygiene | Overbroad exceptions, expired allowlist entries | L1, L2 |

---

## Original Categories (1-20)

### Category 1: Dotfiles

**Threat:** Exposed version control directories, editor configs, and hidden files that leak source code, credentials, or server structure.

**Example paths observed:**
- `/.git/HEAD`
- `/.git/config`
- `/.svn/entries`
- `/.DS_Store`
- `/.gitignore`
- `/.htaccess`

**Finding family:** Request filtering, Path exposure

**Typical rule class:** A (Containment)

---

### Category 2: Script Extensions

**Threat:** Direct execution of server-side scripts that may exist from previous deployments or misconfiguration.

**Example paths observed:**
- `/.env.php`
- `/shell.asp`
- `/cmd.jsp`
- `/test.cgi`
- `/upload.php`

**Finding family:** Request filtering

**Typical rule class:** A (Containment)

---

### Category 3: Source Maps

**Threat:** Client-side source maps that expose original source code, making it easier to find vulnerabilities in JavaScript/CSS.

**Example paths observed:**
- `/app.js.map`
- `/main.css.map`
- `/vendor.js.map`
- `/chunk-*.js.map`

**Finding family:** Path exposure

**Typical rule class:** A (Containment)

---

### Category 4: Config Files

**Threat:** Exposed configuration files containing credentials, API keys, database connection strings, and other secrets.

**Example paths observed:**
- `/.env`
- `/.env.bak`
- `/.env.production`
- `/config.yml`
- `/.npmrc`
- `/wp-config.php.bak`
- `/.aws/credentials`

**Finding family:** Path exposure

**Typical rule class:** A (Containment)

---

### Category 5: WordPress

**Threat:** WordPress-specific exploitation including login brute-force, XML-RPC abuse, plugin vulnerabilities, and admin panel access.

**Example paths observed:**
- `/wp-login.php`
- `/wp-admin/`
- `/xmlrpc.php`
- `/wp-includes/`
- `/wp-content/uploads/`
- `/wp-json/wp/v2/users`

**Finding family:** Request filtering, Brute-force detection

**Typical rule class:** A (Containment)

---

### Category 6: Spring Actuator

**Threat:** Java Spring Boot actuator endpoints that expose application internals, environment variables, and health data.

**Example paths observed:**
- `/actuator/health`
- `/actuator/env`
- `/actuator/info`
- `/actuator/mappings`
- `/jolokia/`

**Finding family:** Path exposure

**Typical rule class:** A (Containment)

---

### Category 7: Swagger/OpenAPI

**Threat:** Exposed API documentation that reveals endpoint structure, parameter types, and authentication mechanisms.

**Example paths observed:**
- `/swagger-ui.html`
- `/api-docs`
- `/openapi.json`
- `/swagger.json`
- `/v2/api-docs`

**Finding family:** Path exposure

**Typical rule class:** A (Containment)

---

### Category 8: PHP/Laravel Debug

**Threat:** Debug interfaces that expose stack traces, environment variables, database queries, and request details.

**Example paths observed:**
- `/_debugbar`
- `/telescope`
- `/phpinfo.php`
- `/_ignition`
- `/_profiler`

**Finding family:** Path exposure

**Typical rule class:** A (Containment)

---

### Category 9: Container/K8s

**Threat:** Exposed container orchestration metadata that enables cluster enumeration and privilege escalation.

**Example paths observed:**
- `/.kube/config`
- `/api/v1/pods`
- `/.docker/config.json`
- `/v2/_catalog`
- `/api/v1/namespaces`

**Finding family:** Device exploitation

**Typical rule class:** A (Containment)

---

### Category 10: JS Dev Tools

**Threat:** Exposed development tooling configuration that reveals build setup, dependencies, and internal paths.

**Example paths observed:**
- `/webpack.config.js`
- `/.babelrc`
- `/vite.config.ts`
- `/@vite/client`
- `/__webpack_hmr`

**Finding family:** Path exposure

**Typical rule class:** A (Containment)

---

### Category 11: Atlassian

**Threat:** Jira/Confluence exploitation including JNDI injection (Log4Shell), authentication bypass, and information disclosure.

**Example paths observed:**
- `/jira/`
- `/confluence/`
- `/%24%7Bjndi:`
- `/login.action`
- `/META-INF/`

**Finding family:** Request filtering

**Typical rule class:** A (Containment)

---

### Category 12: MS Exchange

**Threat:** Microsoft Exchange/OWA exploitation including ProxyShell, ProxyLogon, and autodiscover abuse.

**Example paths observed:**
- `/owa/`
- `/ecp/`
- `/autodiscover/autodiscover.xml`
- `/aspnet_client/`

**Finding family:** Request filtering

**Typical rule class:** A (Containment)

---

### Category 13: GraphQL

**Threat:** GraphQL introspection and abuse that reveals the entire API schema and enables data exfiltration.

**Example paths observed:**
- `/graphql`
- `/graphiql`
- `/?query={__schema}`
- `/api/gql`

**Finding family:** Request filtering

**Typical rule class:** B (Request Handling)

---

### Category 14: Admin Panels

**Threat:** Admin interface discovery for common web applications and hosting control panels.

**Example paths observed:**
- `/admin/`
- `/administrator/`
- `/cpanel/`
- `/phpmyadmin/`
- `/adminer/`
- `/jenkins/`
- `/solr/`

**Finding family:** Request filtering

**Typical rule class:** A (Containment)

---

### Category 15: CVE Probes

**Threat:** Automated scanning for known vulnerabilities using well-known exploit paths.

**Example paths observed:**
- `/cgi-bin/`
- `/..;/`
- `/%2e%2e/`
- `/proxy:http`
- `/__cve_probe`

**Finding family:** IoC matches

**Typical rule class:** A (Containment)

---

### Category 16: WP User Enumeration

**Threat:** WordPress user enumeration to discover valid usernames for brute-force attacks.

**Example paths observed:**
- `/?author=1`
- `/wp-json/wp/v2/users`
- `/?rest_route=/wp/v2/users`

**Finding family:** Enumeration behavior

**Typical rule class:** B (Request Handling)

---

### Category 17: Path Traversal

**Threat:** Directory escape attempts to read files outside the web root, including system files like `/etc/passwd`.

**Example paths observed:**
- `/../../../etc/passwd`
- `/....//....//`
- `/.%2e/.%2e/`
- `/%2e%2e%2f`

**Finding family:** Request filtering

**Typical rule class:** A (Containment)

---

### Category 18: Phishing Kits

**Threat:** Hosted phishing artifacts that mimic legitimate login pages for credential theft.

**Example paths observed:**
- `/office365/`
- `/banking/login.html`
- `/.well-known/` abuse
- `/twint/`

**Finding family:** Request filtering

**Typical rule class:** A (Containment)

---

### Category 19: Backup/Bin Dirs

**Threat:** Exposed backup files and binary directories that contain database dumps, source archives, or executables.

**Example paths observed:**
- `/backup/`
- `/db.sql.gz`
- `/site.tar.gz`
- `/bin/`
- `/dump/`

**Finding family:** Path exposure

**Typical rule class:** A (Containment)

---

### Category 20: Robots/security.txt

**Threat:** Reconnaissance via metadata files that reveal site structure or provide information useful to attackers.

**Example paths observed:**
- `/robots.txt` (excessive probing)
- `/.well-known/security.txt` abuse

**Finding family:** Enumeration behavior

**Typical rule class:** B (Request Handling)

---

## March 2026 Categories (21-35)

### Category 21: HNAP/Router

**Threat:** Home Network Administration Protocol exploitation targeting consumer routers and gateways.

**Example paths observed:**
- `/HNAP1/`
- `/cgi-bin/luci`
- `/goform/`

**Finding family:** Device exploitation

**Typical rule class:** A (Containment)

---

### Category 22: VPN/SSL Gateways

**Threat:** VPN appliance targeting including Fortinet, Pulse Secure, and Cisco ASA exploit paths.

**Example paths observed:**
- `/remote/login`
- `/dana-na/`
- `/+CSCOE+/`
- `/ssl-vpn/`

**Finding family:** Request filtering

**Typical rule class:** A (Containment)

---

### Category 23: Apache Struts

**Threat:** Apache Struts RCE probing exploiting known deserialization and OGNL injection vulnerabilities.

**Example paths observed:**
- `/struts/`
- `/*.action`
- `/devmode.action`
- `/struts2-showcase/`

**Finding family:** Request filtering

**Typical rule class:** A (Containment)

---

### Category 24: Log4Shell/JNDI

**Threat:** JNDI injection attacks (CVE-2021-44228 and variants) attempting remote code execution through Log4j.

**Example paths observed:**
- `/${jndi:ldap://`
- `/${jndi:rmi://`
- `/${jndi:dns://`

**Finding family:** IoC matches

**Typical rule class:** A (Containment)

---

### Category 25: SSH Key/Cloud Creds

**Threat:** Credential file theft targeting SSH keys, AWS credentials, GCP service accounts, and other cloud secrets.

**Example paths observed:**
- `/.ssh/id_rsa`
- `/.aws/credentials`
- `/.gcp/credentials.json`
- `/.ssh/authorized_keys`

**Finding family:** Path exposure

**Typical rule class:** A (Containment)

---

### Category 26: IoT/OEM Devices

**Threat:** IoT management interface exploitation targeting cameras, routers, and embedded devices.

**Example paths observed:**
- `/cgi-bin/ViewLog.asp`
- `/camera/`
- `/ISAPI/`
- `/boaform/`
- `/GponForm/`

**Finding family:** Device exploitation

**Typical rule class:** A (Containment)

---

### Category 27: Package Manager Files

**Threat:** Dependency file exposure that reveals the full technology stack and specific library versions with known vulnerabilities.

**Example paths observed:**
- `/package.json`
- `/composer.json`
- `/Gemfile.lock`
- `/go.sum`
- `/requirements.txt`

**Finding family:** Path exposure

**Typical rule class:** A (Containment)

---

### Category 28: App Settings Files

**Threat:** Application configuration file exposure containing database URLs, API keys, and internal service endpoints.

**Example paths observed:**
- `/appsettings.json`
- `/application.yml`
- `/settings.py`
- `/WEB-INF/web.xml`

**Finding family:** Path exposure

**Typical rule class:** A (Containment)

---

### Category 29: XDEBUG

**Threat:** PHP debug interface exploitation that enables remote code execution through Xdebug sessions.

**Example paths observed:**
- `/?XDEBUG_SESSION_START`
- `/xdebug`
- `/?PHPSTORM`

**Finding family:** Path exposure

**Typical rule class:** A (Containment)

---

### Category 30: Enterprise Apps

**Threat:** Enterprise software probes targeting SAP, Citrix, IBM, and Oracle management interfaces.

**Example paths observed:**
- `/sap/`
- `/Citrix/`
- `/ibm/`
- `/oracle/`

**Finding family:** Request filtering

**Typical rule class:** A (Containment)

---

### Category 31: InfluxDB

**Threat:** Time-series database exposure that enables data exfiltration and unauthorized queries.

**Example paths observed:**
- `/query?db=`
- `/api/v2/buckets`
- `/influxdb/`

**Finding family:** Path exposure

**Typical rule class:** A (Containment)

---

### Category 32: Network Infra

**Threat:** Network device management interface targeting including F5, Cisco, and industrial control systems.

**Example paths observed:**
- `/cgi-bin/config.exp`
- `/level/15/exec/`
- `/tmui/`
- `/portal/redlion`

**Finding family:** Device exploitation

**Typical rule class:** A (Containment)

---

### Category 33: Lotus Notes

**Threat:** Legacy IBM/HCL Lotus Notes/Domino groupware exploitation.

**Example paths observed:**
- `/names.nsf`
- `/domcfg.nsf`
- `/webadmin.nsf`

**Finding family:** Request filtering

**Typical rule class:** A (Containment)

---

### Category 34: Login Discovery

**Threat:** Authentication endpoint enumeration to discover login pages for subsequent brute-force attacks.

**Example paths observed:**
- `/login`
- `/signin`
- `/auth/`
- `/user/login`
- `/api/auth`

**Finding family:** Enumeration behavior, Brute-force detection

**Typical rule class:** B (Request Handling)

---

### Category 35: Misc Exploit Paths

**Threat:** Uncategorized exploit probes that do not fit other categories but indicate reconnaissance or exploitation attempts.

**Example paths observed:**
- `/console/`
- `/debug/`
- `/status`
- `/server-info`
- `/functionRouter`

**Finding family:** Request filtering

**Typical rule class:** A (Containment)
