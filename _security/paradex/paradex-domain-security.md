---
api_specs:
- filename: paradex-websocket-asyncapi.yml
  format: yaml
  label: Paradex WebSocket API
  slug: paradex-websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/paradex/asyncapi/paradex-websocket-asyncapi.yml
- filename: paradex-account-api-openapi.yml
  format: yaml
  label: Paradex Account API
  slug: paradex-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-account-api-openapi.yml
- filename: paradex-algos-api-openapi.yml
  format: yaml
  label: Paradex Algos API
  slug: paradex-algos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-algos-api-openapi.yml
- filename: paradex-authentication-api-openapi.yml
  format: yaml
  label: Paradex Authentication API
  slug: paradex-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-authentication-api-openapi.yml
- filename: paradex-blocktrades-api-openapi.yml
  format: yaml
  label: Paradex Block Trades API
  slug: paradex-blocktrades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-blocktrades-api-openapi.yml
- filename: paradex-insurance-api-openapi.yml
  format: yaml
  label: Paradex Insurance API
  slug: paradex-insurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-insurance-api-openapi.yml
- filename: paradex-liquidations-api-openapi.yml
  format: yaml
  label: Paradex Liquidations API
  slug: paradex-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-liquidations-api-openapi.yml
- filename: paradex-marketmakerprotection-api-openapi.yml
  format: yaml
  label: Paradex Market Maker Protection API
  slug: paradex-marketmakerprotection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-marketmakerprotection-api-openapi.yml
- filename: paradex-markets-api-openapi.yml
  format: yaml
  label: Paradex Markets API
  slug: paradex-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-markets-api-openapi.yml
- filename: paradex-orders-api-openapi.yml
  format: yaml
  label: Paradex Orders API
  slug: paradex-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-orders-api-openapi.yml
- filename: paradex-referrals-api-openapi.yml
  format: yaml
  label: Paradex Referrals API
  slug: paradex-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-referrals-api-openapi.yml
- filename: paradex-rfqs-api-openapi.yml
  format: yaml
  label: Paradex Rfqs API
  slug: paradex-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-rfqs-api-openapi.yml
- filename: paradex-staking-api-openapi.yml
  format: yaml
  label: Paradex Staking API
  slug: paradex-staking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-staking-api-openapi.yml
- filename: paradex-subkey-api-openapi.yml
  format: yaml
  label: Paradex Subkey API
  slug: paradex-subkey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-subkey-api-openapi.yml
- filename: paradex-system-api-openapi.yml
  format: yaml
  label: Paradex System API
  slug: paradex-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-system-api-openapi.yml
- filename: paradex-token-api-openapi.yml
  format: yaml
  label: Paradex Token API
  slug: paradex-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-token-api-openapi.yml
- filename: paradex-trades-api-openapi.yml
  format: yaml
  label: Paradex Trades API
  slug: paradex-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-trades-api-openapi.yml
- filename: paradex-transfers-api-openapi.yml
  format: yaml
  label: Paradex Transfers API
  slug: paradex-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-transfers-api-openapi.yml
- filename: paradex-vaults-api-openapi.yml
  format: yaml
  label: Paradex Vaults API
  slug: paradex-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-vaults-api-openapi.yml
- filename: paradex-xptransfersv2-api-openapi.yml
  format: yaml
  label: Paradex XP Transfers V2 API
  slug: paradex-xptransfersv2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paradex/openapi/paradex-xptransfersv2-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paradex.trade
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 09:05:16 2027 GMT
  host: www.paradex.trade
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb 16 05:23:27 2027 GMT
  host: docs.paradex.trade
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Apr 18 23:59:59 2027 GMT
  host: ws.api.prod.paradex.trade
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Paradex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paradex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Paradex
provider_slug: paradex
slug: paradex-domain-security
source_filename: paradex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paradex.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 09:05:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.paradex.trade\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:23:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: ws.api.prod.paradex.trade\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: paradex.trade\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  -\
  \ 0 issue \"awstrust.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paradex/security/paradex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Derivatives
- Trading
- Perpetual Futures
- DeFi
- WebSocket
- MCP
---
