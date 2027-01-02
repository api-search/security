---
api_specs:
- filename: tickerbot-io-bars-api-openapi.yml
  format: yaml
  label: tickerbot-io Bars API
  slug: tickerbot-io-bars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-bars-api-openapi.yml
- filename: tickerbot-io-devices-api-openapi.yml
  format: yaml
  label: tickerbot-io Devices API
  slug: tickerbot-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-devices-api-openapi.yml
- filename: tickerbot-io-etf-api-openapi.yml
  format: yaml
  label: tickerbot-io ETF API
  slug: tickerbot-io-etf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-etf-api-openapi.yml
- filename: tickerbot-io-events-api-openapi.yml
  format: yaml
  label: tickerbot-io Events API
  slug: tickerbot-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-events-api-openapi.yml
- filename: tickerbot-io-meta-api-openapi.yml
  format: yaml
  label: tickerbot-io Meta API
  slug: tickerbot-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-meta-api-openapi.yml
- filename: tickerbot-io-news-api-openapi.yml
  format: yaml
  label: tickerbot-io News API
  slug: tickerbot-io-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-news-api-openapi.yml
- filename: tickerbot-io-scan-api-openapi.yml
  format: yaml
  label: tickerbot-io Scan API
  slug: tickerbot-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-scan-api-openapi.yml
- filename: tickerbot-io-series-api-openapi.yml
  format: yaml
  label: tickerbot-io Series API
  slug: tickerbot-io-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-series-api-openapi.yml
- filename: tickerbot-io-signals-api-openapi.yml
  format: yaml
  label: tickerbot-io Signals API
  slug: tickerbot-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-signals-api-openapi.yml
- filename: tickerbot-io-tickers-api-openapi.yml
  format: yaml
  label: tickerbot-io Tickers API
  slug: tickerbot-io-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-tickers-api-openapi.yml
- filename: tickerbot-io-universes-api-openapi.yml
  format: yaml
  label: tickerbot-io Universes API
  slug: tickerbot-io-universes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-universes-api-openapi.yml
- filename: tickerbot-io-webhooks-api-openapi.yml
  format: yaml
  label: tickerbot-io Webhooks API
  slug: tickerbot-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-webhooks-api-openapi.yml
- filename: tickerbot-io-websockets-api-openapi.yml
  format: yaml
  label: tickerbot-io WebSockets API
  slug: tickerbot-io-websockets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tickerbot-io/openapi/tickerbot-io-websockets-api-openapi.yml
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
  domain: tickerbot.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar 16 11:39:46 2027 GMT
  host: tickerbot.io
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 21:35:22 2027 GMT
  host: api.tickerbot.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: tickerbot-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tickerbot-io, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: tickerbot-io
provider_slug: tickerbot-io
slug: tickerbot-io-domain-security
source_filename: tickerbot-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tickerbot.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 11:39:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: api.tickerbot.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:35:22 2027 GMT\n  hsts: null\ndomains:\n- domain: tickerbot.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tickerbot-io/security/tickerbot-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Stock Market
- Real-Time Data
- Historical Data
- Financial-Agents
---
