---
api_specs:
- filename: productindex-ai-attribution-api-openapi.yml
  format: yaml
  label: ProductIndex Attribution API
  slug: productindex-ai-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-attribution-api-openapi.yml
- filename: productindex-ai-c-api-openapi.yml
  format: yaml
  label: ProductIndex C API
  slug: productindex-ai-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-c-api-openapi.yml
- filename: productindex-ai-offers-api-openapi.yml
  format: yaml
  label: ProductIndex Offers API
  slug: productindex-ai-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-offers-api-openapi.yml
- filename: productindex-ai-org-api-openapi.yml
  format: yaml
  label: ProductIndex Org API
  slug: productindex-ai-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-org-api-openapi.yml
- filename: productindex-ai-p-api-openapi.yml
  format: yaml
  label: ProductIndex P API
  slug: productindex-ai-p-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-p-api-openapi.yml
- filename: productindex-ai-search-api-openapi.yml
  format: yaml
  label: ProductIndex Search API
  slug: productindex-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productindex-ai/openapi/productindex-ai-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: productindex.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 13:06:08 2027 GMT
  host: productindex.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ProductIndex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ProductIndex, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ProductIndex
provider_slug: productindex-ai
slug: productindex-ai-domain-security
source_filename: productindex-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: productindex.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:06:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: productindex.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/productindex-ai/security/productindex-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Marketplace
- Artificial Intelligence
- E-Commerce
- Product Discovery
- Agents
---
