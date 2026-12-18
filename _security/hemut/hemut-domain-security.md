---
api_specs:
- filename: hemut-tools-api-openapi.yml
  format: yaml
  label: Hemut Tools API
  slug: hemut-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hemut/openapi/hemut-tools-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: hemut.com
  spf: true
hosts:
- cert_expires: Mar  1 08:38:58 2027 GMT
  host: www.hemut.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hemut Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hemut, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hemut
provider_slug: hemut
slug: hemut-domain-security
source_filename: hemut-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hemut.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 08:38:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hemut.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hemut/security/hemut-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Trucking
- Transportation Management System
- Logistics
- Freight
- Dispatch
- Fleet Management
- Artificial Intelligence
---
