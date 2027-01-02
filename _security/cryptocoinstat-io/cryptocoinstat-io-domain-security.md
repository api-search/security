---
api_specs:
- filename: cryptocoinstat-io-addresses-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Addresses API
  slug: cryptocoinstat-io-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-addresses-api-openapi.yml
- filename: cryptocoinstat-io-categories-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Categories API
  slug: cryptocoinstat-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-categories-api-openapi.yml
- filename: cryptocoinstat-io-contracts-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Contracts API
  slug: cryptocoinstat-io-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-contracts-api-openapi.yml
- filename: cryptocoinstat-io-exchanges-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Exchanges API
  slug: cryptocoinstat-io-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-exchanges-api-openapi.yml
- filename: cryptocoinstat-io-lists-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Lists API
  slug: cryptocoinstat-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-lists-api-openapi.yml
- filename: cryptocoinstat-io-market-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Market API
  slug: cryptocoinstat-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-market-api-openapi.yml
- filename: cryptocoinstat-io-signals-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Signals API
  slug: cryptocoinstat-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-signals-api-openapi.yml
- filename: cryptocoinstat-io-tokens-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Tokens API
  slug: cryptocoinstat-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-tokens-api-openapi.yml
- filename: cryptocoinstat-io-watchlist-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Watchlist API
  slug: cryptocoinstat-io-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-watchlist-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cryptocoinstat.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 14 03:43:15 2027 GMT
  host: cryptocoinstat.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CryptoCoinStat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CryptoCoinStat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CryptoCoinStat
provider_slug: cryptocoinstat-io
slug: cryptocoinstat-io-domain-security
source_filename: cryptocoinstat-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cryptocoinstat.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:43:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cryptocoinstat.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cryptocoinstat-io/security/cryptocoinstat-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptocurrency
- Market Data
- Blockchain
- On-Chain Analytics
- MCP
- Tokens
---
