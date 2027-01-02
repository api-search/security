---
api_specs:
- filename: coupondroid-es-a2a-api-openapi.yml
  format: yaml
  label: Coupondroid España A2a API
  slug: coupondroid-es-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-es/openapi/coupondroid-es-a2a-api-openapi.yml
- filename: coupondroid-es-auth-md-api-openapi.yml
  format: yaml
  label: Coupondroid España Auth.md API
  slug: coupondroid-es-auth-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-es/openapi/coupondroid-es-auth-md-api-openapi.yml
- filename: coupondroid-es-llms-txt-api-openapi.yml
  format: yaml
  label: Coupondroid España Llms.txt API
  slug: coupondroid-es-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-es/openapi/coupondroid-es-llms-txt-api-openapi.yml
- filename: coupondroid-es-mcp-api-openapi.yml
  format: yaml
  label: Coupondroid España MCP API
  slug: coupondroid-es-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-es/openapi/coupondroid-es-mcp-api-openapi.yml
- filename: coupondroid-es-well-known-api-openapi.yml
  format: yaml
  label: Coupondroid España .well Known API
  slug: coupondroid-es-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-es/openapi/coupondroid-es-well-known-api-openapi.yml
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
  domain: coupondroid.es
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 21:20:31 2027 GMT
  host: coupondroid.es
  hsts: true
  hsts_max_age: 31556952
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
name: Coupondroid España Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coupondroid España, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Coupondroid España
provider_slug: coupondroid-es
slug: coupondroid-es-domain-security
source_filename: coupondroid-es-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coupondroid.es\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 21:20:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: coupondroid.es\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coupondroid-es/security/coupondroid-es-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Coupons
- Deals
- Discounts
- E-Commerce
- Shopping
- Spain
- MCP
---
