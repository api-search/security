---
api_specs:
- filename: rayana-ai-analyst-api-openapi.yml
  format: yaml
  label: Rayana AI Analyst API
  slug: rayana-ai-analyst-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-analyst-api-openapi.yml
- filename: rayana-ai-articles-api-openapi.yml
  format: yaml
  label: Rayana AI Articles API
  slug: rayana-ai-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-articles-api-openapi.yml
- filename: rayana-ai-briefs-api-openapi.yml
  format: yaml
  label: Rayana AI Briefs API
  slug: rayana-ai-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-briefs-api-openapi.yml
- filename: rayana-ai-macro-api-openapi.yml
  format: yaml
  label: Rayana AI Macro API
  slug: rayana-ai-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-macro-api-openapi.yml
- filename: rayana-ai-meta-api-openapi.yml
  format: yaml
  label: Rayana AI Meta API
  slug: rayana-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-meta-api-openapi.yml
- filename: rayana-ai-portfolios-api-openapi.yml
  format: yaml
  label: Rayana AI Portfolios API
  slug: rayana-ai-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-portfolios-api-openapi.yml
- filename: rayana-ai-rankings-api-openapi.yml
  format: yaml
  label: Rayana AI Rankings API
  slug: rayana-ai-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-rankings-api-openapi.yml
- filename: rayana-ai-rotation-api-openapi.yml
  format: yaml
  label: Rayana AI Rotation API
  slug: rayana-ai-rotation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-rotation-api-openapi.yml
- filename: rayana-ai-search-api-openapi.yml
  format: yaml
  label: Rayana AI Search API
  slug: rayana-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-search-api-openapi.yml
- filename: rayana-ai-signals-api-openapi.yml
  format: yaml
  label: Rayana AI Signals API
  slug: rayana-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-signals-api-openapi.yml
- filename: rayana-ai-tickers-api-openapi.yml
  format: yaml
  label: Rayana AI Tickers API
  slug: rayana-ai-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-tickers-api-openapi.yml
- filename: rayana-ai-trends-api-openapi.yml
  format: yaml
  label: Rayana AI Trends API
  slug: rayana-ai-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-trends-api-openapi.yml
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
  domain: rayana.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 16 07:40:01 2027 GMT
  host: rayana.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 00:13:22 2027 GMT
  host: api.rayana.ai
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
name: Rayana AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rayana AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Rayana AI
provider_slug: rayana-ai
slug: rayana-ai-domain-security
source_filename: rayana-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rayana.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 07:40:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.rayana.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:13:22 2027 GMT\n  hsts: null\ndomains:\n- domain: rayana.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rayana-ai/security/rayana-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Artificial Intelligence
- Investment
- Research
- Quant
---
