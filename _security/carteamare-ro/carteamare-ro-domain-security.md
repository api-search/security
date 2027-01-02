---
api_specs:
- filename: carteamare-ro-openapi.yml
  format: yaml
  label: CarteaMare API
  slug: carteamare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carteamare-ro/openapi/carteamare-ro-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: carteamare.ro
  spf: true
hosts:
- cert_expires: Feb  9 20:23:47 2027 GMT
  host: carteamare.ro
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CarteaMare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CarteaMare, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CarteaMare
provider_slug: carteamare-ro
slug: carteamare-ro-domain-security
source_filename: carteamare-ro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: carteamare.ro\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 20:23:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: carteamare.ro\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carteamare-ro/security/carteamare-ro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Company Data
- Romania
- Business Registry
- Financial Statements
- VAT
- Tax
- KYB
- MCP
---
