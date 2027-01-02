---
api_specs:
- filename: buywhere-ai-auth-api-openapi.yml
  format: yaml
  label: BuyWhere Auth API
  slug: buywhere-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-auth-api-openapi.yml
- filename: buywhere-ai-categories-api-openapi.yml
  format: yaml
  label: BuyWhere Categories API
  slug: buywhere-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-categories-api-openapi.yml
- filename: buywhere-ai-featured-api-openapi.yml
  format: yaml
  label: BuyWhere Featured API
  slug: buywhere-ai-featured-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-featured-api-openapi.yml
- filename: buywhere-ai-products-api-openapi.yml
  format: yaml
  label: BuyWhere Products API
  slug: buywhere-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-products-api-openapi.yml
- filename: buywhere-ai-usage-api-openapi.yml
  format: yaml
  label: BuyWhere Usage API
  slug: buywhere-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/buywhere-ai/openapi/buywhere-ai-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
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
- cert_expires: Feb 14 19:31:04 2027 GMT
  host: buywhere.ai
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
provider_slug: buywhere-ai
slug: buywhere-ai-domain-security
source_filename: buywhere-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: buywhere.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:31:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: buywhere.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buywhere-ai/security/buywhere-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Product Catalog
- E-Commerce
- Price Comparison
- Shopping Agents
- MCP
- Singapore
- Retail
---
