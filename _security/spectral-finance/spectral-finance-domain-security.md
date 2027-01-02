---
api_specs:
- filename: spectral-finance-consumption-chat-completions-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Chat Completions API'
  slug: spectral-finance-consumption-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-chat-completions-api-openapi.yml
- filename: spectral-finance-consumption-messages-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Messages API'
  slug: spectral-finance-consumption-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-messages-api-openapi.yml
- filename: spectral-finance-consumption-models-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Models API'
  slug: spectral-finance-consumption-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-models-api-openapi.yml
- filename: spectral-finance-consumption-responses-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Responses API'
  slug: spectral-finance-consumption-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-responses-api-openapi.yml
- filename: spectral-finance-consumption-usage-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Consumption: Usage API'
  slug: spectral-finance-consumption-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-consumption-usage-api-openapi.yml
- filename: spectral-finance-platform-credentials-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Platform: Credentials API'
  slug: spectral-finance-platform-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-platform-credentials-api-openapi.yml
- filename: spectral-finance-platform-oauth-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Platform: OAuth API'
  slug: spectral-finance-platform-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-platform-oauth-api-openapi.yml
- filename: spectral-finance-trading-accounts-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Accounts API'
  slug: spectral-finance-trading-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-accounts-api-openapi.yml
- filename: spectral-finance-trading-instruments-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Instruments API'
  slug: spectral-finance-trading-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-instruments-api-openapi.yml
- filename: spectral-finance-trading-markets-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Markets API'
  slug: spectral-finance-trading-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-markets-api-openapi.yml
- filename: spectral-finance-trading-orders-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Orders API'
  slug: spectral-finance-trading-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-orders-api-openapi.yml
- filename: spectral-finance-trading-trades-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Trades API'
  slug: spectral-finance-trading-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-trades-api-openapi.yml
- filename: spectral-finance-trading-transfers-api-openapi.yml
  format: yaml
  label: 'Spectral Labs Trading: Transfers API'
  slug: spectral-finance-trading-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spectral-finance/openapi/spectral-finance-trading-transfers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spectrallabs.xyz
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thegrid.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 08:18:50 2027 GMT
  host: www.spectrallabs.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 12:19:30 2027 GMT
  host: thegrid.ai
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
- cert_expires: Feb 13 12:19:30 2027 GMT
  host: api.thegrid.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Spectral Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spectral Labs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Spectral Labs
provider_slug: spectral-finance
slug: spectral-finance-domain-security
source_filename: spectral-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spectrallabs.xyz\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:18:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: thegrid.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:19:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.thegrid.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:19:30 2027 GMT\n  hsts: null\ndomains:\n- domain: spectrallabs.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n- domain: thegrid.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spectral-finance/security/spectral-finance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Inference
- LLM
- Marketplace
- Trading
- OpenAI-Compatible
- MCP
- Agents
- Web3
---
