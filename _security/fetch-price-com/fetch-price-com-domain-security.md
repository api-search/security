---
api_specs:
- filename: fetch-price-com-agents-api-openapi.yml
  format: yaml
  label: POLICYANDPLAY LTD Agents API
  slug: fetch-price-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetch-price-com/openapi/fetch-price-com-agents-api-openapi.yml
- filename: fetch-price-com-products-api-openapi.yml
  format: yaml
  label: POLICYANDPLAY LTD Products API
  slug: fetch-price-com-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetch-price-com/openapi/fetch-price-com-products-api-openapi.yml
- filename: fetch-price-com-service-api-openapi.yml
  format: yaml
  label: POLICYANDPLAY LTD Service API
  slug: fetch-price-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetch-price-com/openapi/fetch-price-com-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fetch-price.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 04:57:06 2027 GMT
  host: fetch-price.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 29 04:57:06 2027 GMT
  host: api.fetch-price.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: POLICYANDPLAY LTD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for POLICYANDPLAY LTD, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: POLICYANDPLAY LTD
provider_slug: fetch-price-com
slug: fetch-price-com-domain-security
source_filename: fetch-price-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fetch-price.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 04:57:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fetch-price.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 04:57:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fetch-price.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fetch-price-com/security/fetch-price-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Price Comparison
- Product Search
- E-Commerce
- Affiliates
- Marketplace
- Shopping
- eBay
- United Kingdom
- AI Agents
- A2A
- MCP
---
