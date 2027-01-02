---
api_specs:
- filename: coupondroid-mx-a2a-api-openapi.yml
  format: yaml
  label: Coupondroid México A2a API
  slug: coupondroid-mx-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-mx/openapi/coupondroid-mx-a2a-api-openapi.yml
- filename: coupondroid-mx-auth-md-api-openapi.yml
  format: yaml
  label: Coupondroid México Auth.md API
  slug: coupondroid-mx-auth-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-mx/openapi/coupondroid-mx-auth-md-api-openapi.yml
- filename: coupondroid-mx-llms-txt-api-openapi.yml
  format: yaml
  label: Coupondroid México Llms.txt API
  slug: coupondroid-mx-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-mx/openapi/coupondroid-mx-llms-txt-api-openapi.yml
- filename: coupondroid-mx-mcp-api-openapi.yml
  format: yaml
  label: Coupondroid México MCP API
  slug: coupondroid-mx-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-mx/openapi/coupondroid-mx-mcp-api-openapi.yml
- filename: coupondroid-mx-well-known-api-openapi.yml
  format: yaml
  label: Coupondroid México .well Known API
  slug: coupondroid-mx-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coupondroid-mx/openapi/coupondroid-mx-well-known-api-openapi.yml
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
  domain: coupondroid.mx
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 15:17:27 2027 GMT
  host: coupondroid.mx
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
name: Coupondroid México Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Coupondroid México, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Coupondroid México
provider_slug: coupondroid-mx
slug: coupondroid-mx-domain-security
source_filename: coupondroid-mx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coupondroid.mx\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:17:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: coupondroid.mx\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coupondroid-mx/security/coupondroid-mx-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Coupons
- Discounts
- Deals
- E-Commerce
- Mexico
- Affiliate Marketing
- MCP
---
