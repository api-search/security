---
api_specs:
- filename: sistaminuten-se-services-api-openapi.yml
  format: yaml
  label: Sistaminuten Services API
  slug: sistaminuten-se-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sistaminuten-se/openapi/sistaminuten-se-services-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sistaminuten.se
  spf: true
hosts:
- cert_expires: Jan 29 10:59:46 2027 GMT
  host: sistaminuten.se
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sistaminuten Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sistaminuten, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Sistaminuten
provider_slug: sistaminuten-se
slug: sistaminuten-se-domain-security
source_filename: sistaminuten-se-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sistaminuten.se\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 10:59:46 2027 GMT\n  hsts: false\ndomains:\n- domain: sistaminuten.se\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sistaminuten-se/security/sistaminuten-se-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Travel
- Marketplace
- Sweden
- Holiday
- Last Minute
---
