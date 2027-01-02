---
api_specs:
- filename: shumi-ai-account-api-openapi.yml
  format: yaml
  label: Shumi AI Account API
  slug: shumi-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-account-api-openapi.yml
- filename: shumi-ai-ask-api-openapi.yml
  format: yaml
  label: Shumi AI Ask API
  slug: shumi-ai-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-ask-api-openapi.yml
- filename: shumi-ai-categories-api-openapi.yml
  format: yaml
  label: Shumi AI Categories API
  slug: shumi-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-categories-api-openapi.yml
- filename: shumi-ai-coins-api-openapi.yml
  format: yaml
  label: Shumi AI Coins API
  slug: shumi-ai-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-coins-api-openapi.yml
- filename: shumi-ai-market-api-openapi.yml
  format: yaml
  label: Shumi AI Market API
  slug: shumi-ai-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-market-api-openapi.yml
- filename: shumi-ai-rwa-api-openapi.yml
  format: yaml
  label: Shumi AI RWA API
  slug: shumi-ai-rwa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-rwa-api-openapi.yml
- filename: shumi-ai-sentiment-api-openapi.yml
  format: yaml
  label: Shumi AI Sentiment API
  slug: shumi-ai-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-sentiment-api-openapi.yml
- filename: shumi-ai-streaming-api-openapi.yml
  format: yaml
  label: Shumi AI Streaming API
  slug: shumi-ai-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-streaming-api-openapi.yml
- filename: shumi-ai-tracking-api-openapi.yml
  format: yaml
  label: Shumi AI Tracking API
  slug: shumi-ai-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-tracking-api-openapi.yml
- filename: shumi-ai-trade-decisions-api-openapi.yml
  format: yaml
  label: Shumi AI Trade decisions API
  slug: shumi-ai-trade-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-trade-decisions-api-openapi.yml
- filename: shumi-ai-unlocks-api-openapi.yml
  format: yaml
  label: Shumi AI Unlocks API
  slug: shumi-ai-unlocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-unlocks-api-openapi.yml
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
  domain: shumi.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 22:57:21 2027 GMT
  host: shumi.ai
  hsts: false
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
- cert_expires: Mar  9 11:45:44 2027 GMT
  host: docs.shumi.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 10 07:49:26 2027 GMT
  host: api.shumi.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Shumi AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shumi AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Shumi AI
provider_slug: shumi-ai
slug: shumi-ai-domain-security
source_filename: shumi-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shumi.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 22:57:21 2027 GMT\n  hsts: false\n- host: docs.shumi.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 11:45:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.shumi.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 07:49:26 2027 GMT\n  hsts: null\ndomains:\n- domain: shumi.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shumi-ai/security/shumi-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Cryptocurrency
- Market Analysis
- Trading
---
