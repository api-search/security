---
api_specs:
- filename: polymarket-asyncapi.yml
  format: yaml
  label: Polymarket WebSocket
  slug: websocket
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/polymarket/refs/heads/main/asyncapi/polymarket-asyncapi.yml
- filename: polymarket-clob-market-data-api-openapi.yml
  format: yaml
  label: Polymarket CLOB Market Data API
  slug: polymarket-clob-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-clob-market-data-api-openapi.yml
- filename: polymarket-clob-trade-api-openapi.yml
  format: yaml
  label: Polymarket CLOB Trade API
  slug: polymarket-clob-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-clob-trade-api-openapi.yml
- filename: polymarket-gamma-events-api-openapi.yml
  format: yaml
  label: Polymarket Gamma Events API
  slug: polymarket-gamma-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-gamma-events-api-openapi.yml
- filename: polymarket-gamma-markets-api-openapi.yml
  format: yaml
  label: Polymarket Gamma Markets API
  slug: polymarket-gamma-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-gamma-markets-api-openapi.yml
- filename: polymarket-blp-api-openapi.yml
  format: yaml
  label: Polymarket Blp API
  slug: polymarket-blp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-blp-api-openapi.yml
- filename: polymarket-data-api-openapi.yml
  format: yaml
  label: Polymarket Data API
  slug: polymarket-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-data-api-openapi.yml
- filename: polymarket-info-api-openapi.yml
  format: yaml
  label: Polymarket Info API
  slug: polymarket-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-info-api-openapi.yml
- filename: polymarket-market-data-api-openapi.yml
  format: yaml
  label: Polymarket Market Data API
  slug: polymarket-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-market-data-api-openapi.yml
- filename: polymarket-markets-api-openapi.yml
  format: yaml
  label: Polymarket Markets API
  slug: polymarket-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-markets-api-openapi.yml
- filename: polymarket-notifications-api-openapi.yml
  format: yaml
  label: Polymarket Notifications API
  slug: polymarket-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-notifications-api-openapi.yml
- filename: polymarket-rebates-api-openapi.yml
  format: yaml
  label: Polymarket Rebates API
  slug: polymarket-rebates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-rebates-api-openapi.yml
- filename: polymarket-rewards-api-openapi.yml
  format: yaml
  label: Polymarket Rewards API
  slug: polymarket-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-rewards-api-openapi.yml
- filename: polymarket-account-api-openapi.yml
  format: yaml
  label: Polymarket Account API
  slug: polymarket-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-account-api-openapi.yml
- filename: polymarket-trade-api-openapi.yml
  format: yaml
  label: Polymarket Trade API
  slug: polymarket-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/polymarket/openapi/polymarket-trade-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: polymarket.com
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Feb 10 14:02:12 2027 GMT
  host: polymarket.com
  hsts: true
  hsts_max_age: 7776000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 19 10:49:25 2027 GMT
  host: docs.polymarket.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 14:02:12 2027 GMT
  host: clob.polymarket.com
  hsts: true
  hsts_max_age: 7776000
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
name: Polymarket Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Polymarket, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Polymarket
provider_slug: polymarket
slug: polymarket-domain-security
source_filename: polymarket-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: polymarket.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:02:12 2027 GMT\n  hsts: true\n  hsts_max_age: 7776000\n- host: docs.polymarket.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:49:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: clob.polymarket.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:02:12 2027 GMT\n  hsts: true\n  hsts_max_age: 7776000\ndomains:\n- domain: polymarket.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\
  \n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/polymarket/security/polymarket-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Prediction Markets
- DeFi
- Polygon
- Order Book
- Cryptocurrency
- Markets
- Polymarket
- Real-Time
---
