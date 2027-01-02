---
api_specs:
- filename: askgina-ai-archive-json-api-openapi.yml
  format: yaml
  label: Ask Gina Archive.json API
  slug: askgina-ai-archive-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-archive-json-api-openapi.yml
- filename: askgina-ai-data-hot-json-api-openapi.yml
  format: yaml
  label: Ask Gina Data Hot.json API
  slug: askgina-ai-data-hot-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-data-hot-json-api-openapi.yml
- filename: askgina-ai-data-json-api-openapi.yml
  format: yaml
  label: Ask Gina Data.json API
  slug: askgina-ai-data-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-data-json-api-openapi.yml
- filename: askgina-ai-search-api-openapi.yml
  format: yaml
  label: Ask Gina Search API
  slug: askgina-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askgina-ai/openapi/askgina-ai-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: askgina.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 22 22:33:58 2027 GMT
  host: askgina.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ask Gina Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ask Gina, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Ask Gina
provider_slug: askgina-ai
slug: askgina-ai-domain-security
source_filename: askgina-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: askgina.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 22:33:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: askgina.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/askgina-ai/security/askgina-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Cryptocurrency
- Trading
- Prediction Markets
- AI Agents
- MCP
- Finance
- Cybersecurity
- DeFi
---
