---
api_specs:
- filename: buywhere-categories-api-openapi.yml
  format: yaml
  label: BuyWhere Categories API
  slug: buywhere-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere/openapi/buywhere-categories-api-openapi.yml
- filename: buywhere-products-api-openapi.yml
  format: yaml
  label: BuyWhere Products API
  slug: buywhere-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere/openapi/buywhere-products-api-openapi.yml
- filename: buywhere-auth-api-openapi.yml
  format: yaml
  label: BuyWhere Auth API
  slug: buywhere-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere/openapi/buywhere-auth-api-openapi.yml
- filename: buywhere-featured-api-openapi.yml
  format: yaml
  label: BuyWhere Featured API
  slug: buywhere-featured-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere/openapi/buywhere-featured-api-openapi.yml
- filename: buywhere-usage-api-openapi.yml
  format: yaml
  label: BuyWhere Usage API
  slug: buywhere-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere/openapi/buywhere-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: buywhere.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 03:10:15 2027 GMT
  host: api.buywhere.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BuyWhere Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BuyWhere, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: BuyWhere
provider_slug: buywhere
slug: buywhere-domain-security
source_filename: buywhere-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.buywhere.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 03:10:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: buywhere.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buywhere/security/buywhere-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Shopping
- Price Comparison
- SEA
- Southeast Asia
- AI Agents
- Product Catalog
- A2A
---
