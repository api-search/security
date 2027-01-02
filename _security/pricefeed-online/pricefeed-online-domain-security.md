---
api_specs:
- filename: pricefeed-online-catalog-api-openapi.yml
  format: yaml
  label: PriceFeed Catalog API
  slug: pricefeed-online-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricefeed-online/openapi/pricefeed-online-catalog-api-openapi.yml
- filename: pricefeed-online-cryptocompare-compatible-api-openapi.yml
  format: yaml
  label: PriceFeed Crypto Compare Compatible API
  slug: pricefeed-online-cryptocompare-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricefeed-online/openapi/pricefeed-online-cryptocompare-compatible-api-openapi.yml
- filename: pricefeed-online-data-quality-api-openapi.yml
  format: yaml
  label: PriceFeed Data quality API
  slug: pricefeed-online-data-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricefeed-online/openapi/pricefeed-online-data-quality-api-openapi.yml
- filename: pricefeed-online-rates-api-openapi.yml
  format: yaml
  label: PriceFeed Rates API
  slug: pricefeed-online-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricefeed-online/openapi/pricefeed-online-rates-api-openapi.yml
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
  domain: pricefeed.online
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 21:15:29 2027 GMT
  host: pricefeed.online
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PriceFeed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PriceFeed, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: PriceFeed
provider_slug: pricefeed-online
slug: pricefeed-online-domain-security
source_filename: pricefeed-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pricefeed.online\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 21:15:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pricefeed.online\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pricefeed-online/security/pricefeed-online-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Cryptocurrency
- Fiat
- Price Data
---
