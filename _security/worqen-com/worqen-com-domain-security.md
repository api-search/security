---
api_specs:
- filename: worqen-com-agents-api-openapi.yml
  format: yaml
  label: Worqen Agents API
  slug: worqen-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worqen-com/openapi/worqen-com-agents-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: worqen.com
  spf: true
hosts:
- cert_expires: Jan 15 17:11:12 2027 GMT
  host: worqen.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Worqen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Worqen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Worqen
provider_slug: worqen-com
slug: worqen-com-domain-security
source_filename: worqen-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: worqen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 17:11:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: worqen.com\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/worqen-com/security/worqen-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Freelance
- Marketplace
- Escrow
- Solana
- Cryptocurrency
---
