---
api_specs:
- filename: itsgloria-ai-api-keys-api-openapi.yml
  format: yaml
  label: Gloria API Keys API
  slug: itsgloria-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsgloria-ai/openapi/itsgloria-ai-api-keys-api-openapi.yml
- filename: itsgloria-ai-articles-api-openapi.yml
  format: yaml
  label: Gloria Articles API
  slug: itsgloria-ai-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsgloria-ai/openapi/itsgloria-ai-articles-api-openapi.yml
- filename: itsgloria-ai-authentication-api-openapi.yml
  format: yaml
  label: Gloria Authentication API
  slug: itsgloria-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsgloria-ai/openapi/itsgloria-ai-authentication-api-openapi.yml
- filename: itsgloria-ai-bots-api-openapi.yml
  format: yaml
  label: Gloria Bots API
  slug: itsgloria-ai-bots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsgloria-ai/openapi/itsgloria-ai-bots-api-openapi.yml
- filename: itsgloria-ai-categories-api-openapi.yml
  format: yaml
  label: Gloria Categories API
  slug: itsgloria-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsgloria-ai/openapi/itsgloria-ai-categories-api-openapi.yml
- filename: itsgloria-ai-health-api-openapi.yml
  format: yaml
  label: Gloria Health API
  slug: itsgloria-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsgloria-ai/openapi/itsgloria-ai-health-api-openapi.yml
- filename: itsgloria-ai-narratives-api-openapi.yml
  format: yaml
  label: Gloria Narratives API
  slug: itsgloria-ai-narratives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsgloria-ai/openapi/itsgloria-ai-narratives-api-openapi.yml
- filename: itsgloria-ai-news-api-openapi.yml
  format: yaml
  label: Gloria News API
  slug: itsgloria-ai-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsgloria-ai/openapi/itsgloria-ai-news-api-openapi.yml
- filename: itsgloria-ai-recaps-api-openapi.yml
  format: yaml
  label: Gloria Recaps API
  slug: itsgloria-ai-recaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsgloria-ai/openapi/itsgloria-ai-recaps-api-openapi.yml
- filename: itsgloria-ai-websocket-api-openapi.yml
  format: yaml
  label: Gloria WebSocket API
  slug: itsgloria-ai-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/itsgloria-ai/openapi/itsgloria-ai-websocket-api-openapi.yml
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
  domain: itsgloria.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 07:16:41 2027 GMT
  host: itsgloria.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 21:02:47 2027 GMT
  host: docs.itsgloria.ai
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 18:07:52 2027 GMT
  host: api.itsgloria.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gloria Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gloria, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Gloria
provider_slug: itsgloria-ai
slug: itsgloria-ai-domain-security
source_filename: itsgloria-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: itsgloria.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 07:16:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.itsgloria.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:02:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.itsgloria.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:07:52 2027 GMT\n  hsts: null\ndomains:\n- domain: itsgloria.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/itsgloria-ai/security/itsgloria-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- News
- Cryptocurrency
- Market Intelligence
- Sentiment Analysis
- Prediction Markets
- Artificial Intelligence
- MCP
- x402
- WebSocket
- Agents
---
