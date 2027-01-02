---
api_specs:
- filename: bitrue-bitrue-api-api-openapi.yml
  format: yaml
  label: Bitrue Bitrue API
  slug: bitrue-bitrue-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitrue/openapi/bitrue-bitrue-api-api-openapi.yml
- filename: bitrue-etf-api-openapi.yml
  format: yaml
  label: Bitrue Etf API
  slug: bitrue-etf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitrue/openapi/bitrue-etf-api-openapi.yml
- filename: bitrue-fapi-api-openapi.yml
  format: yaml
  label: Bitrue Fapi API
  slug: bitrue-fapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitrue/openapi/bitrue-fapi-api-openapi.yml
- filename: bitrue-history-api-openapi.yml
  format: yaml
  label: Bitrue History API
  slug: bitrue-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitrue/openapi/bitrue-history-api-openapi.yml
- filename: bitrue-market-api-openapi.yml
  format: yaml
  label: Bitrue Market API
  slug: bitrue-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitrue/openapi/bitrue-market-api-openapi.yml
- filename: bitrue-mytrades-api-openapi.yml
  format: yaml
  label: Bitrue My Trades API
  slug: bitrue-mytrades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitrue/openapi/bitrue-mytrades-api-openapi.yml
- filename: bitrue-order-api-openapi.yml
  format: yaml
  label: Bitrue Order API
  slug: bitrue-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitrue/openapi/bitrue-order-api-openapi.yml
- filename: bitrue-poseidon-api-openapi.yml
  format: yaml
  label: Bitrue Poseidon API
  slug: bitrue-poseidon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitrue/openapi/bitrue-poseidon-api-openapi.yml
- filename: bitrue-sapi-api-openapi.yml
  format: yaml
  label: Bitrue Sapi API
  slug: bitrue-sapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitrue/openapi/bitrue-sapi-api-openapi.yml
- filename: bitrue-ticker-api-openapi.yml
  format: yaml
  label: Bitrue Ticker API
  slug: bitrue-ticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitrue/openapi/bitrue-ticker-api-openapi.yml
- filename: bitrue-user-stream-api-openapi.yml
  format: yaml
  label: Bitrue User Stream API
  slug: bitrue-user-stream-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitrue/openapi/bitrue-user-stream-api-openapi.yml
- filename: bitrue-withdraw-api-openapi.yml
  format: yaml
  label: Bitrue Withdraw API
  slug: bitrue-withdraw-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitrue/openapi/bitrue-withdraw-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: bitrue.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
hosts:
- cert_expires: May 16 23:59:59 2027 GMT
  host: www.bitrue.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 18 00:05:50 2027 GMT
  host: openapi.bitrue.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: May 17 06:57:49 2027 GMT
  host: fapi.bitrue.com
  hsts: false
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
name: Bitrue Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bitrue, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bitrue
provider_slug: bitrue
slug: bitrue-domain-security
source_filename: bitrue-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bitrue.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: openapi.bitrue.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 18 00:05:50 2027 GMT\n  hsts: null\n- host: fapi.bitrue.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 17 06:57:49 2027 GMT\n  hsts: false\ndomains:\n- domain: bitrue.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"globalsign.com\"\n  -\
  \ 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - globalsign\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bitrue/security/bitrue-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Futures
- Market Data
- WebSocket
---
