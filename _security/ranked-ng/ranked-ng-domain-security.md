---
description: ''
domains:
- caa:
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-22'
    index:
    - alpn:
      - h2
      target: ranked.ng
    published: true
  dnssec: true
  domain: ranked.ng
  spf: false
hosts:
- cert_expires: Feb 15 16:47:40 2027 GMT
  host: ranked.ng
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ranked Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ranked, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Ranked
provider_slug: ranked-ng
slug: ranked-ng-domain-security
source_filename: ranked-ng-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ranked.ng\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 16:47:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: ranked.ng\n  dnssec: true\n  caa:\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: true\n    index:\n    - target: ranked.ng\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/ranked-ng/security/ranked-ng-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Business
- Directory
- Nigeria
- Rankings
- Data
---
