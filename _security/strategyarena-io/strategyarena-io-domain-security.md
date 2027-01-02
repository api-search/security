---
api_specs:
- filename: strategyarena-io-bot-battle-api-openapi.yml
  format: yaml
  label: Strategy Arena Bot Battle API
  slug: strategyarena-io-bot-battle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-bot-battle-api-openapi.yml
- filename: strategyarena-io-docs-api-openapi.yml
  format: yaml
  label: Strategy Arena Docs API
  slug: strategyarena-io-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-docs-api-openapi.yml
- filename: strategyarena-io-leaderboard-api-openapi.yml
  format: yaml
  label: Strategy Arena Leaderboard API
  slug: strategyarena-io-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-leaderboard-api-openapi.yml
- filename: strategyarena-io-openapi-lite-json-api-openapi.yml
  format: yaml
  label: Strategy Arena Openapi Lite.json API
  slug: strategyarena-io-openapi-lite-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-openapi-lite-json-api-openapi.yml
- filename: strategyarena-io-oracle-api-openapi.yml
  format: yaml
  label: Strategy Arena Oracle API
  slug: strategyarena-io-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-oracle-api-openapi.yml
- filename: strategyarena-io-predictions-api-openapi.yml
  format: yaml
  label: Strategy Arena Predictions API
  slug: strategyarena-io-predictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-predictions-api-openapi.yml
- filename: strategyarena-io-register-api-openapi.yml
  format: yaml
  label: Strategy Arena Register API
  slug: strategyarena-io-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strategyarena-io/openapi/strategyarena-io-register-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: strategyarena.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 13:19:51 2027 GMT
  host: strategyarena.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Strategy Arena Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Strategy Arena, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Strategy Arena
provider_slug: strategyarena-io
slug: strategyarena-io-domain-security
source_filename: strategyarena-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: strategyarena.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 13:19:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: strategyarena.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/strategyarena-io/security/strategyarena-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Trading
- Backtesting
- Pine Script
- Finance
---
