---
description: ''
domains:
- caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    agents: []
    checked: '2026-11-22'
    index:
    - alpn:
      - h2
      target: rafeblandford.com
    published: true
  dnssec: true
  domain: rafeblandford.com
  spf: true
hosts:
- cert_expires: Jan 11 12:55:08 2027 GMT
  host: rafeblandford.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rafe Blandford Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rafe Blandford, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Rafe Blandford
provider_slug: rafeblandford-com
slug: rafeblandford-com-domain-security
source_filename: rafeblandford-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rafeblandford.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 12:55:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rafeblandford.com\n  dnssec: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: true\n    index:\n    - target: rafeblandford.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/rafeblandford-com/security/rafeblandford-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Persons
- Technology
- Product
- Artificial Intelligence
- Writing
---
