---
api_specs:
- filename: kraken-asyncapi.yml
  format: yaml
  label: Kraken Spot WebSocket API v2
  slug: kraken-spot-websocket-api-v2
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/kraken/asyncapi/kraken-asyncapi.yml
- filename: kraken-account-api-openapi.yml
  format: yaml
  label: Kraken Account API
  slug: kraken-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-account-api-openapi.yml
- filename: kraken-account-data-api-openapi.yml
  format: yaml
  label: Kraken Account Data API
  slug: kraken-account-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-account-data-api-openapi.yml
- filename: kraken-auth-api-openapi.yml
  format: yaml
  label: Kraken Auth API
  slug: kraken-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-auth-api-openapi.yml
- filename: kraken-charts-api-openapi.yml
  format: yaml
  label: Kraken Charts API
  slug: kraken-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-charts-api-openapi.yml
- filename: kraken-earn-api-openapi.yml
  format: yaml
  label: Kraken Earn API
  slug: kraken-earn-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-earn-api-openapi.yml
- filename: kraken-funding-api-openapi.yml
  format: yaml
  label: Kraken Funding API
  slug: kraken-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-funding-api-openapi.yml
- filename: kraken-history-api-openapi.yml
  format: yaml
  label: Kraken History API
  slug: kraken-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-history-api-openapi.yml
- filename: kraken-subaccounts-api-openapi.yml
  format: yaml
  label: Kraken Subaccounts API
  slug: kraken-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-subaccounts-api-openapi.yml
- filename: kraken-transfers-api-openapi.yml
  format: yaml
  label: Kraken Transfers API
  slug: kraken-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-transfers-api-openapi.yml
- filename: kraken-websocket-api-openapi.yml
  format: yaml
  label: Kraken WebSocket API
  slug: kraken-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-websocket-api-openapi.yml
- filename: kraken-funding-beta-api-openapi.yml
  format: yaml
  label: Kraken Funding Beta API
  slug: kraken-funding-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-funding-beta-api-openapi.yml
- filename: kraken-transparency-api-openapi.yml
  format: yaml
  label: Kraken Transparency API
  slug: kraken-transparency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-transparency-api-openapi.yml
- filename: kraken-market-data-api-openapi.yml
  format: yaml
  label: Kraken Market Data API
  slug: kraken-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-market-data-api-openapi.yml
- filename: kraken-trading-api-openapi.yml
  format: yaml
  label: Kraken Trading API
  slug: kraken-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kraken/openapi/kraken-trading-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: true
  domain: kraken.com
  spf: true
hosts:
- cert_expires: Jan 24 02:17:17 2027 GMT
  host: www.kraken.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar  4 09:09:48 2027 GMT
  host: docs.kraken.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 23 12:57:16 2027 GMT
  host: ws.kraken.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kraken Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kraken, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Kraken
provider_slug: kraken
slug: kraken-domain-security
source_filename: kraken-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kraken.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 02:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.kraken.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 09:09:48 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: ws.kraken.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 12:57:16 2027 GMT\n  hsts: null\ndomains:\n- domain: kraken.com\n  dnssec: true\n  caa:\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kraken/security/kraken-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Kraken
- Cryptocurrency
- Exchange
- Trading
- Market Data
- Spot Trading
- Futures
- Derivatives
- Staking
- Earn
- NFT
- WebSocket
- FIX
- Custody
- OTC
- Prime Brokerage
- Embed
- OAuth
- Public APIs
- Real-Time
- Authentication
---
