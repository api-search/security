---
api_specs:
- filename: storerouter-ai-brands-api-openapi.yml
  format: yaml
  label: StoreRouter Brands API
  slug: storerouter-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storerouter-ai/openapi/storerouter-ai-brands-api-openapi.yml
- filename: storerouter-ai-platform-catalog-api-api-openapi.yml
  format: yaml
  label: StoreRouter Platform Catalog API
  slug: storerouter-ai-platform-catalog-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storerouter-ai/openapi/storerouter-ai-platform-catalog-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: storerouter.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 01:06:32 2027 GMT
  host: storerouter.ai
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
name: StoreRouter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StoreRouter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: StoreRouter
provider_slug: storerouter-ai
slug: storerouter-ai-domain-security
source_filename: storerouter-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: storerouter.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 01:06:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: storerouter.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/storerouter-ai/security/storerouter-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- E-Commerce
- Product Data
- Product Search
- AI Agents
- MCP
- Catalog
- Retail
---
