---
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:dev@inevent.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: inevent.com
  spf: true
hosts:
- cert_expires: Mar  1 15:52:14 2027 GMT
  host: inevent.com
  hsts: true
  hsts_max_age: 600
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: InEvent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for InEvent, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: InEvent
provider_slug: inevent
slug: inevent-domain-security
source_filename: inevent-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inevent.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 15:52:14 2027 GMT\n  hsts: true\n  hsts_max_age: 600\ndomains:\n- domain: inevent.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:dev@inevent.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inevent/security/inevent-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Event Management
- Software-as-a-Service
- Virtual Events
- Hybrid Events
---
