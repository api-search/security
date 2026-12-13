---
description: ''
domains:
- caa:
  - 0 iodef "mailto:ssl-reports@geowealth.com"
  - 0 issue "digicert.com"
  - 0 issuewild "amazon.com"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: geowealth.com
  spf: true
hosts:
- cert_expires: Feb 20 19:19:29 2027 GMT
  host: geowealth.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Geowealth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Geowealth, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Geowealth
provider_slug: geowealth
slug: geowealth-domain-security
source_filename: geowealth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geowealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 19:19:29 2027 GMT\n  hsts: false\ndomains:\n- domain: geowealth.com\n  dnssec: false\n  caa:\n  - 0 iodef \"mailto:ssl-reports@geowealth.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geowealth/security/geowealth-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Asset Management
- Turnkey Asset Management Platform
- Advisor Technology
- Portfolio Solutions
- Services & Support
- Financial Technology
---
