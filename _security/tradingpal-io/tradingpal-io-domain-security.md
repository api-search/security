---
api_specs:
- filename: tradingpal-io-account-api-openapi.yml
  format: yaml
  label: TradingPal Account API
  slug: tradingpal-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-account-api-openapi.yml
- filename: tradingpal-io-demo-api-openapi.yml
  format: yaml
  label: TradingPal Demo API
  slug: tradingpal-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-demo-api-openapi.yml
- filename: tradingpal-io-docs-api-openapi.yml
  format: yaml
  label: TradingPal Docs API
  slug: tradingpal-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-docs-api-openapi.yml
- filename: tradingpal-io-families-api-openapi.yml
  format: yaml
  label: TradingPal Families API
  slug: tradingpal-io-families-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-families-api-openapi.yml
- filename: tradingpal-io-keys-api-openapi.yml
  format: yaml
  label: TradingPal Keys API
  slug: tradingpal-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-keys-api-openapi.yml
- filename: tradingpal-io-patterns-api-openapi.yml
  format: yaml
  label: TradingPal Patterns API
  slug: tradingpal-io-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-patterns-api-openapi.yml
- filename: tradingpal-io-scan-api-openapi.yml
  format: yaml
  label: TradingPal Scan API
  slug: tradingpal-io-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-scan-api-openapi.yml
- filename: tradingpal-io-tickers-api-openapi.yml
  format: yaml
  label: TradingPal Tickers API
  slug: tradingpal-io-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradingpal-io/openapi/tradingpal-io-tickers-api-openapi.yml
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
  domain: tradingpal.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  5 08:13:01 2027 GMT
  host: tradingpal.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 10:18:47 2027 GMT
  host: api.tradingpal.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TradingPal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TradingPal, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TradingPal
provider_slug: tradingpal-io
slug: tradingpal-io-domain-security
source_filename: tradingpal-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tradingpal.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 08:13:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tradingpal.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 10:18:47 2027 GMT\n  hsts: null\ndomains:\n- domain: tradingpal.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tradingpal-io/security/tradingpal-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Stock Market
- Cryptocurrency
- Trading Tools
- Breakout Scanner
---
