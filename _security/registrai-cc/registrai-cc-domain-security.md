---
api_specs:
- filename: registrai-cc-indices-api-openapi.yml
  format: yaml
  label: Registrai Indices API
  slug: registrai-cc-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/registrai-cc/openapi/registrai-cc-indices-api-openapi.yml
- filename: registrai-cc-members-api-openapi.yml
  format: yaml
  label: Registrai Members API
  slug: registrai-cc-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/registrai-cc/openapi/registrai-cc-members-api-openapi.yml
- filename: registrai-cc-paid-api-openapi.yml
  format: yaml
  label: Registrai Paid API
  slug: registrai-cc-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/registrai-cc/openapi/registrai-cc-paid-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: registrai.cc
  spf: true
hosts:
- cert_expires: Jan  3 23:44:51 2027 GMT
  host: registrai.cc
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Registrai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Registrai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Registrai
provider_slug: registrai-cc
slug: registrai-cc-domain-security
source_filename: registrai-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: registrai.cc\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 23:44:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: registrai.cc\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/registrai-cc/security/registrai-cc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data
- Blockchain
- Directory
- Arc
---
