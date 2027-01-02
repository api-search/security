---
api_specs:
- filename: toolvet-app-agents-paid-api-openapi.yml
  format: yaml
  label: ToolVet Agents (paid) API
  slug: toolvet-app-agents-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolvet-app/openapi/toolvet-app-agents-paid-api-openapi.yml
- filename: toolvet-app-free-api-openapi.yml
  format: yaml
  label: ToolVet Free API
  slug: toolvet-app-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolvet-app/openapi/toolvet-app-free-api-openapi.yml
- filename: toolvet-app-vendors-paid-api-openapi.yml
  format: yaml
  label: ToolVet Vendors (paid) API
  slug: toolvet-app-vendors-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/toolvet-app/openapi/toolvet-app-vendors-paid-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: toolvet.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 12:23:05 2027 GMT
  host: toolvet.app
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ToolVet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ToolVet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ToolVet
provider_slug: toolvet-app
slug: toolvet-app-domain-security
source_filename: toolvet-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: toolvet.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 12:23:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: toolvet.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/toolvet-app/security/toolvet-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- API Directory
- API scoring
- x402 Payments
- Weather APIs
- Search APIs
- Onchain crypto
- Developer Tools
---
