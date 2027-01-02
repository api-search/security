---
api_specs:
- filename: fxratesapi-convert-api-openapi.yml
  format: yaml
  label: FXRatesAPI Convert API
  slug: fxratesapi-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxratesapi/openapi/fxratesapi-convert-api-openapi.yml
- filename: fxratesapi-currencies-api-openapi.yml
  format: yaml
  label: FXRatesAPI Currencies API
  slug: fxratesapi-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxratesapi/openapi/fxratesapi-currencies-api-openapi.yml
- filename: fxratesapi-historical-rates-api-openapi.yml
  format: yaml
  label: FXRatesAPI Historical Rates API
  slug: fxratesapi-historical-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxratesapi/openapi/fxratesapi-historical-rates-api-openapi.yml
- filename: fxratesapi-latest-rates-api-openapi.yml
  format: yaml
  label: FXRatesAPI Latest Rates API
  slug: fxratesapi-latest-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxratesapi/openapi/fxratesapi-latest-rates-api-openapi.yml
- filename: fxratesapi-time-series-api-openapi.yml
  format: yaml
  label: FXRatesAPI Time-Series API
  slug: fxratesapi-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fxratesapi/openapi/fxratesapi-time-series-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fxratesapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 07:23:10 2027 GMT
  host: fxratesapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 22:43:17 2027 GMT
  host: api.fxratesapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FXRatesAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FXRatesAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FXRatesAPI
provider_slug: fxratesapi
slug: fxratesapi-domain-security
source_filename: fxratesapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fxratesapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 07:23:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.fxratesapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 22:43:17 2027 GMT\n  hsts: null\ndomains:\n- domain: fxratesapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fxratesapi/security/fxratesapi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Foreign Exchange
- Currency
- Exchange Rates
- Currency Conversion
- Historical Rates
- Financial Data
- Cryptocurrency
---
