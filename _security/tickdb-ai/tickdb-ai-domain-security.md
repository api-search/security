---
api_specs:
- filename: tickdb-ai-account-api-openapi.yml
  format: yaml
  label: tickdb-ai Account API
  slug: tickdb-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickdb-ai/openapi/tickdb-ai-account-api-openapi.yml
- filename: tickdb-ai-fundamentals-capital-actions-api-openapi.yml
  format: yaml
  label: tickdb-ai Fundamentals Capital Actions API
  slug: tickdb-ai-fundamentals-capital-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickdb-ai/openapi/tickdb-ai-fundamentals-capital-actions-api-openapi.yml
- filename: tickdb-ai-fundamentals-company-api-openapi.yml
  format: yaml
  label: tickdb-ai Fundamentals Company API
  slug: tickdb-ai-fundamentals-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickdb-ai/openapi/tickdb-ai-fundamentals-company-api-openapi.yml
- filename: tickdb-ai-fundamentals-events-api-openapi.yml
  format: yaml
  label: tickdb-ai Fundamentals Events API
  slug: tickdb-ai-fundamentals-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickdb-ai/openapi/tickdb-ai-fundamentals-events-api-openapi.yml
- filename: tickdb-ai-fundamentals-financials-api-openapi.yml
  format: yaml
  label: tickdb-ai Fundamentals Financials API
  slug: tickdb-ai-fundamentals-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickdb-ai/openapi/tickdb-ai-fundamentals-financials-api-openapi.yml
- filename: tickdb-ai-fundamentals-holders-api-openapi.yml
  format: yaml
  label: tickdb-ai Fundamentals Holders API
  slug: tickdb-ai-fundamentals-holders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickdb-ai/openapi/tickdb-ai-fundamentals-holders-api-openapi.yml
- filename: tickdb-ai-fundamentals-valuation-industry-api-openapi.yml
  format: yaml
  label: tickdb-ai Fundamentals Valuation Industry API
  slug: tickdb-ai-fundamentals-valuation-industry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickdb-ai/openapi/tickdb-ai-fundamentals-valuation-industry-api-openapi.yml
- filename: tickdb-ai-market-api-openapi.yml
  format: yaml
  label: tickdb-ai Market API
  slug: tickdb-ai-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickdb-ai/openapi/tickdb-ai-market-api-openapi.yml
- filename: tickdb-ai-symbols-api-openapi.yml
  format: yaml
  label: tickdb-ai Symbols API
  slug: tickdb-ai-symbols-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickdb-ai/openapi/tickdb-ai-symbols-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: tickdb.ai
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb  3 06:11:28 2027 GMT
  host: tickdb.ai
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
- cert_expires: Feb 11 13:18:38 2027 GMT
  host: api.tickdb.ai
  hsts: null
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
name: tickdb-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tickdb-ai, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: tickdb-ai
provider_slug: tickdb-ai
slug: tickdb-ai-domain-security
source_filename: tickdb-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tickdb.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 06:11:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tickdb.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:18:38 2027 GMT\n  hsts: null\ndomains:\n- domain: tickdb.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tickdb-ai/security/tickdb-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Finance
- Market Data
- Real-Time
---
