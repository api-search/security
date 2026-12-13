---
api_specs:
- filename: ispbills-openapi.yml
  format: yaml
  label: ISPbills Public API
  slug: ispbills-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ispbills/openapi/ispbills-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-04'
    index:
    - alpn:
      - h2
      target: ispbills.com
    published: true
  dnssec: true
  domain: ispbills.com
  spf: true
hosts:
- cert_expires: Jan  9 01:43:39 2027 GMT
  host: ispbills.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan  4 18:53:20 2027 GMT
  host: app.ispbills.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ISPbills Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ISPbills, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ISPbills
provider_slug: ispbills
slug: ispbills-domain-security
source_filename: ispbills-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ispbills.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 01:43:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.ispbills.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 18:53:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: ispbills.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-04'\n    published: true\n    index:\n    - target: ispbills.com\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/ispbills/security/ispbills-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- ISP
- Billing
- RADIUS
- Network Operations
- Mikro Tik
- FTTH
- MCP
---
