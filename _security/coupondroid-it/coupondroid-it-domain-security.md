---
api_specs:
- filename: coupondroid-it-a2a-api-openapi.yml
  format: yaml
  label: Coupondroid Italia A2a API
  slug: coupondroid-it-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-it/openapi/coupondroid-it-a2a-api-openapi.yml
- filename: coupondroid-it-auth-md-api-openapi.yml
  format: yaml
  label: Coupondroid Italia Auth.md API
  slug: coupondroid-it-auth-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-it/openapi/coupondroid-it-auth-md-api-openapi.yml
- filename: coupondroid-it-llms-txt-api-openapi.yml
  format: yaml
  label: Coupondroid Italia Llms.txt API
  slug: coupondroid-it-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-it/openapi/coupondroid-it-llms-txt-api-openapi.yml
- filename: coupondroid-it-mcp-api-openapi.yml
  format: yaml
  label: Coupondroid Italia MCP API
  slug: coupondroid-it-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-it/openapi/coupondroid-it-mcp-api-openapi.yml
- filename: coupondroid-it-well-known-api-openapi.yml
  format: yaml
  label: Coupondroid Italia .well Known API
  slug: coupondroid-it-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-it/openapi/coupondroid-it-well-known-api-openapi.yml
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
  domain: coupondroid.it
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 12:17:41 2027 GMT
  host: coupondroid.it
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
name: Coupondroid Italia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coupondroid Italia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Coupondroid Italia
provider_slug: coupondroid-it
slug: coupondroid-it-domain-security
source_filename: coupondroid-it-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coupondroid.it\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 12:17:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: coupondroid.it\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coupondroid-it/security/coupondroid-it-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Coupons
- Discount Codes
- Deals
- E-Commerce
- Affiliate Marketing
- Italy
- MCP
---
