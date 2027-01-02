---
api_specs:
- filename: cryptonews-account-api-openapi.yml
  format: yaml
  label: CryptoNews API Account API
  slug: cryptonews-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptonews/openapi/cryptonews-account-api-openapi.yml
- filename: cryptonews-categories-api-openapi.yml
  format: yaml
  label: CryptoNews API Categories API
  slug: cryptonews-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptonews/openapi/cryptonews-categories-api-openapi.yml
- filename: cryptonews-digest-api-openapi.yml
  format: yaml
  label: CryptoNews API Digest API
  slug: cryptonews-digest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptonews/openapi/cryptonews-digest-api-openapi.yml
- filename: cryptonews-news-api-openapi.yml
  format: yaml
  label: CryptoNews API News API
  slug: cryptonews-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptonews/openapi/cryptonews-news-api-openapi.yml
- filename: cryptonews-prices-api-openapi.yml
  format: yaml
  label: CryptoNews API Prices API
  slug: cryptonews-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptonews/openapi/cryptonews-prices-api-openapi.yml
- filename: cryptonews-sentiment-stats-api-openapi.yml
  format: yaml
  label: CryptoNews API Sentiment & Stats API
  slug: cryptonews-sentiment-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptonews/openapi/cryptonews-sentiment-stats-api-openapi.yml
- filename: cryptonews-trending-api-openapi.yml
  format: yaml
  label: CryptoNews API Trending API
  slug: cryptonews-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptonews/openapi/cryptonews-trending-api-openapi.yml
- filename: cryptonews-whale-transactions-api-openapi.yml
  format: yaml
  label: CryptoNews API Whale Transactions API
  slug: cryptonews-whale-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptonews/openapi/cryptonews-whale-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cryptonews-api.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 10:15:56 2027 GMT
  host: cryptonews-api.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CryptoNews API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CryptoNews API, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: CryptoNews API
provider_slug: cryptonews
slug: cryptonews-domain-security
source_filename: cryptonews-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cryptonews-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  9 10:15:56 2027 GMT\n  hsts: false\ndomains:\n- domain: cryptonews-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cryptonews/security/cryptonews-domain-security.yml
summary_line: TLSv1.2
tags:
- Cryptocurrency
- News
- Sentiment Analysis
- Bitcoin
- Market Data
- Whale Transactions
- Crypto Prices
---
