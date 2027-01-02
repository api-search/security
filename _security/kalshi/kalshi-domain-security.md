---
api_specs:
- filename: asyncapi.yaml
  format: yaml
  label: Kalshi WebSocket Streaming API
  slug: websocket
  spec_type: AsyncAPI
  url: https://docs.kalshi.com/asyncapi.yaml
- filename: asyncapi.yaml
  format: yaml
  label: Kalshi AsyncAPI Specification
  slug: asyncapi
  spec_type: AsyncAPI
  url: https://docs.kalshi.com/asyncapi.yaml
- filename: kalshi-account-api-openapi.yml
  format: yaml
  label: Kalshi Account API
  slug: kalshi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-account-api-openapi.yml
- filename: kalshi-api-keys-api-openapi.yml
  format: yaml
  label: Kalshi API Keys API
  slug: kalshi-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-api-keys-api-openapi.yml
- filename: kalshi-communications-api-openapi.yml
  format: yaml
  label: Kalshi Communications API
  slug: kalshi-communications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-communications-api-openapi.yml
- filename: kalshi-events-api-openapi.yml
  format: yaml
  label: Kalshi Events API
  slug: kalshi-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-events-api-openapi.yml
- filename: kalshi-exchange-api-openapi.yml
  format: yaml
  label: Kalshi Exchange API
  slug: kalshi-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-exchange-api-openapi.yml
- filename: kalshi-fcm-api-openapi.yml
  format: yaml
  label: Kalshi Fcm API
  slug: kalshi-fcm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-fcm-api-openapi.yml
- filename: kalshi-historical-api-openapi.yml
  format: yaml
  label: Kalshi Historical API
  slug: kalshi-historical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-historical-api-openapi.yml
- filename: kalshi-incentive-programs-api-openapi.yml
  format: yaml
  label: Kalshi Incentive Programs API
  slug: kalshi-incentive-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-incentive-programs-api-openapi.yml
- filename: kalshi-live-data-api-openapi.yml
  format: yaml
  label: Kalshi Live Data API
  slug: kalshi-live-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-live-data-api-openapi.yml
- filename: kalshi-market-api-openapi.yml
  format: yaml
  label: Kalshi Market API
  slug: kalshi-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-market-api-openapi.yml
- filename: kalshi-milestone-api-openapi.yml
  format: yaml
  label: Kalshi Milestone API
  slug: kalshi-milestone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-milestone-api-openapi.yml
- filename: kalshi-multivariate-api-openapi.yml
  format: yaml
  label: Kalshi Multivariate API
  slug: kalshi-multivariate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-multivariate-api-openapi.yml
- filename: kalshi-order-groups-api-openapi.yml
  format: yaml
  label: Kalshi Order Groups API
  slug: kalshi-order-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-order-groups-api-openapi.yml
- filename: kalshi-orders-api-openapi.yml
  format: yaml
  label: Kalshi Orders API
  slug: kalshi-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-orders-api-openapi.yml
- filename: kalshi-portfolio-api-openapi.yml
  format: yaml
  label: Kalshi Portfolio API
  slug: kalshi-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-portfolio-api-openapi.yml
- filename: kalshi-search-api-openapi.yml
  format: yaml
  label: Kalshi Search API
  slug: kalshi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-search-api-openapi.yml
- filename: kalshi-structured-targets-api-openapi.yml
  format: yaml
  label: Kalshi Structured Targets API
  slug: kalshi-structured-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalshi/openapi/kalshi-structured-targets-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kalshi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - openai
  - slack
  - stripe
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kalshi.co
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 26 11:37:03 2027 GMT
  host: kalshi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 19:53:16 2027 GMT
  host: docs.kalshi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  9 19:48:42 2027 GMT
  host: demo-api.kalshi.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kalshi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kalshi, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Kalshi
provider_slug: kalshi
slug: kalshi-domain-security
source_filename: kalshi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kalshi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 11:37:03 2027 GMT\n  hsts: null\n- host: docs.kalshi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 19:53:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: demo-api.kalshi.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  9 19:48:42 2027 GMT\n  hsts: null\ndomains:\n- domain: kalshi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n \
  \ - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: kalshi.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kalshi/security/kalshi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Prediction Markets
- Event Contracts
- Exchange
- CFTC
- Trading
- Markets
- Real-Time
---
