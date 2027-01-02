---
api_specs:
- filename: ripio-book-api-openapi.yml
  format: yaml
  label: Ripio Book API
  slug: ripio-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-book-api-openapi.yml
- filename: ripio-cryptocurrency-deposits-api-openapi.yml
  format: yaml
  label: Ripio Cryptocurrency Deposits API
  slug: ripio-cryptocurrency-deposits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-cryptocurrency-deposits-api-openapi.yml
- filename: ripio-cryptocurrency-withdrawals-api-openapi.yml
  format: yaml
  label: Ripio Cryptocurrency Withdrawals API
  slug: ripio-cryptocurrency-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-cryptocurrency-withdrawals-api-openapi.yml
- filename: ripio-general-endpoints-api-openapi.yml
  format: yaml
  label: Ripio General endpoints API
  slug: ripio-general-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-general-endpoints-api-openapi.yml
- filename: ripio-orders-api-openapi.yml
  format: yaml
  label: Ripio Orders API
  slug: ripio-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-orders-api-openapi.yml
- filename: ripio-public-api-openapi.yml
  format: yaml
  label: Ripio Public API
  slug: ripio-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-public-api-openapi.yml
- filename: ripio-ticker-api-openapi.yml
  format: yaml
  label: Ripio Ticker API
  slug: ripio-ticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-ticker-api-openapi.yml
- filename: ripio-ticket-api-openapi.yml
  format: yaml
  label: Ripio Ticket API
  slug: ripio-ticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-ticket-api-openapi.yml
- filename: ripio-transactions-api-openapi.yml
  format: yaml
  label: Ripio Transactions API
  slug: ripio-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-transactions-api-openapi.yml
- filename: ripio-user-api-openapi.yml
  format: yaml
  label: Ripio User API
  slug: ripio-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-user-api-openapi.yml
- filename: ripio-wallets-api-openapi.yml
  format: yaml
  label: Ripio Wallets API
  slug: ripio-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-wallets-api-openapi.yml
- filename: ripio-websocket-api-api-openapi.yml
  format: yaml
  label: Ripio WebSocket API
  slug: ripio-websocket-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-websocket-api-api-openapi.yml
- filename: ripio-websocket-stream-api-openapi.yml
  format: yaml
  label: Ripio WebSocket Stream API
  slug: ripio-websocket-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ripio/openapi/ripio-websocket-stream-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ripio.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ripiotrade.co
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  1 14:37:33 2027 GMT
  host: www.ripio.com
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Jan 22 08:43:41 2027 GMT
  host: apidocs.ripiotrade.co
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Jan 22 08:43:41 2027 GMT
  host: api.ripiotrade.co
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Ripio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ripio, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Ripio
provider_slug: ripio
slug: ripio-domain-security
source_filename: ripio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ripio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 14:37:33 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: apidocs.ripiotrade.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 08:43:41 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.ripiotrade.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 08:43:41 2027 GMT\n  hsts: null\ndomains:\n- domain: ripio.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n \
  \ txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: ripiotrade.co\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ripio/security/ripio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Blockchain
- Latin America
- Bitcoin
- Stablecoins
---
