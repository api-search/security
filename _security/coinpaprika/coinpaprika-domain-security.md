---
api_specs:
- filename: coinpaprika-coins-api-openapi.yml
  format: yaml
  label: CoinPaprika Coins API
  slug: coinpaprika-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinpaprika/openapi/coinpaprika-coins-api-openapi.yml
- filename: coinpaprika-global-api-openapi.yml
  format: yaml
  label: CoinPaprika Global API
  slug: coinpaprika-global-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinpaprika/openapi/coinpaprika-global-api-openapi.yml
- filename: coinpaprika-search-api-openapi.yml
  format: yaml
  label: CoinPaprika Search API
  slug: coinpaprika-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinpaprika/openapi/coinpaprika-search-api-openapi.yml
- filename: coinpaprika-ticker-api-openapi.yml
  format: yaml
  label: CoinPaprika Ticker API
  slug: coinpaprika-ticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinpaprika/openapi/coinpaprika-ticker-api-openapi.yml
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
  domain: coinpaprika.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - openai
  - stripe
hosts:
- cert_expires: Feb 15 13:12:30 2027 GMT
  host: coinpaprika.com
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
- cert_expires: Jan 28 08:54:02 2027 GMT
  host: docs.coinpaprika.com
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
- cert_expires: Feb 15 13:12:30 2027 GMT
  host: api.coinpaprika.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CoinPaprika Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CoinPaprika, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: CoinPaprika
provider_slug: coinpaprika
slug: coinpaprika-domain-security
source_filename: coinpaprika-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: coinpaprika.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 13:12:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.coinpaprika.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 08:54:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.coinpaprika.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 13:12:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: coinpaprika.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\
  \ []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/coinpaprika/security/coinpaprika-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Cryptocurrency
- Market Data
- Finance
- OHLCV
- Blockchain
---
