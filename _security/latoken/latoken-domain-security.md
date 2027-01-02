---
api_specs:
- filename: latoken-account-api-openapi.yml
  format: yaml
  label: LATOKEN Account API
  slug: latoken-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-account-api-openapi.yml
- filename: latoken-appealcontroller-api-openapi.yml
  format: yaml
  label: LATOKEN Appeal Controller API
  slug: latoken-appealcontroller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-appealcontroller-api-openapi.yml
- filename: latoken-bulkorder-api-openapi.yml
  format: yaml
  label: LATOKEN Bulk Order API
  slug: latoken-bulkorder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-bulkorder-api-openapi.yml
- filename: latoken-chart-api-openapi.yml
  format: yaml
  label: LATOKEN Chart API
  slug: latoken-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-chart-api-openapi.yml
- filename: latoken-chatcontroller-api-openapi.yml
  format: yaml
  label: LATOKEN Chat Controller API
  slug: latoken-chatcontroller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-chatcontroller-api-openapi.yml
- filename: latoken-currency-api-openapi.yml
  format: yaml
  label: LATOKEN Currency API
  slug: latoken-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-currency-api-openapi.yml
- filename: latoken-offercontroller-api-openapi.yml
  format: yaml
  label: LATOKEN Offer Controller API
  slug: latoken-offercontroller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-offercontroller-api-openapi.yml
- filename: latoken-order-api-openapi.yml
  format: yaml
  label: LATOKEN Order API
  slug: latoken-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-order-api-openapi.yml
- filename: latoken-ordercontroller-api-openapi.yml
  format: yaml
  label: LATOKEN Order Controller API
  slug: latoken-ordercontroller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-ordercontroller-api-openapi.yml
- filename: latoken-pair-api-openapi.yml
  format: yaml
  label: LATOKEN Pair API
  slug: latoken-pair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-pair-api-openapi.yml
- filename: latoken-paymentmethodcontroller-api-openapi.yml
  format: yaml
  label: LATOKEN Payment Method Controller API
  slug: latoken-paymentmethodcontroller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-paymentmethodcontroller-api-openapi.yml
- filename: latoken-spot-api-openapi.yml
  format: yaml
  label: LATOKEN Spot API
  slug: latoken-spot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-spot-api-openapi.yml
- filename: latoken-stoporder-api-openapi.yml
  format: yaml
  label: LATOKEN Stop Order API
  slug: latoken-stoporder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-stoporder-api-openapi.yml
- filename: latoken-ticker-api-openapi.yml
  format: yaml
  label: LATOKEN Ticker API
  slug: latoken-ticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-ticker-api-openapi.yml
- filename: latoken-time-api-openapi.yml
  format: yaml
  label: LATOKEN Time API
  slug: latoken-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-time-api-openapi.yml
- filename: latoken-trade-api-openapi.yml
  format: yaml
  label: LATOKEN Trade API
  slug: latoken-trade-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-trade-api-openapi.yml
- filename: latoken-transaction-api-openapi.yml
  format: yaml
  label: LATOKEN Transaction API
  slug: latoken-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-transaction-api-openapi.yml
- filename: latoken-transfer-api-openapi.yml
  format: yaml
  label: LATOKEN Transfer API
  slug: latoken-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-transfer-api-openapi.yml
- filename: latoken-usercontroller-api-openapi.yml
  format: yaml
  label: LATOKEN User Controller API
  slug: latoken-usercontroller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-usercontroller-api-openapi.yml
- filename: latoken-orderbook-api-openapi.yml
  format: yaml
  label: LATOKEN Orderbook API
  slug: latoken-orderbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/latoken/openapi/latoken-orderbook-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: latoken.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 23:46:31 2027 GMT
  host: latoken.com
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
- cert_expires: Mar  4 23:46:31 2027 GMT
  host: api.latoken.com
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
name: LATOKEN Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LATOKEN, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: LATOKEN
provider_slug: latoken
slug: latoken-domain-security
source_filename: latoken-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: latoken.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:46:31 2027 GMT\n  hsts: false\n- host: api.latoken.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:46:31 2027 GMT\n  hsts: null\ndomains:\n- domain: latoken.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/latoken/security/latoken-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Market Data
- P2P
- WebSocket
---
