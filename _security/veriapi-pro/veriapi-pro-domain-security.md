---
api_specs:
- filename: veriapi-pro-api-openapi.json
  format: json
  label: VeriApi.Pro API
  slug: veriapi-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veriapi-pro/openapi/_original/veriapi-pro-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: veriapi.pro
  spf: true
hosts:
- cert_expires: Jan 30 19:09:09 2027 GMT
  host: veriapi.pro
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VeriApi.Pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VeriApi.Pro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VeriApi.Pro
provider_slug: veriapi-pro
slug: veriapi-pro-domain-security
source_filename: veriapi-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: veriapi.pro\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 19:09:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: veriapi.pro\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/veriapi-pro/security/veriapi-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
