---
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:info@radzen.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: true
  domain: radzen.com
  spf: true
hosts:
- cert_expires: Feb  5 17:55:34 2027 GMT
  host: radzen.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Radzen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Radzen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Radzen
provider_slug: radzen-com
slug: radzen-com-domain-security
source_filename: radzen-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: radzen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 17:55:34 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: radzen.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:info@radzen.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/radzen-com/security/radzen-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Blazor
- Low-Code
- Artificial Intelligence
- Development
---
