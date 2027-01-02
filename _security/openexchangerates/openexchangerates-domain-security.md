---
api_specs:
- filename: openexchangerates-convert-api-openapi.yml
  format: yaml
  label: Open Exchange Rates Convert API
  slug: openexchangerates-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openexchangerates/openapi/openexchangerates-convert-api-openapi.yml
- filename: openexchangerates-currencies-api-openapi.yml
  format: yaml
  label: Open Exchange Rates Currencies API
  slug: openexchangerates-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openexchangerates/openapi/openexchangerates-currencies-api-openapi.yml
- filename: openexchangerates-ohlc-api-openapi.yml
  format: yaml
  label: Open Exchange Rates OHLC API
  slug: openexchangerates-ohlc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openexchangerates/openapi/openexchangerates-ohlc-api-openapi.yml
- filename: openexchangerates-time-series-api-openapi.yml
  format: yaml
  label: Open Exchange Rates Time Series API
  slug: openexchangerates-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openexchangerates/openapi/openexchangerates-time-series-api-openapi.yml
- filename: openexchangerates-usage-api-openapi.yml
  format: yaml
  label: Open Exchange Rates Usage API
  slug: openexchangerates-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openexchangerates/openapi/openexchangerates-usage-api-openapi.yml
- filename: openexchangerates-rates-api-openapi.yml
  format: yaml
  label: Open Exchange Rates API
  slug: openexchangerates-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openexchangerates/openapi/openexchangerates-rates-api-openapi.yml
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
  domain: openexchangerates.org
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 18 11:51:22 2027 GMT
  host: openexchangerates.org
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 29 18:49:05 2027 GMT
  host: docs.openexchangerates.org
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Open Exchange Rates Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Exchange Rates, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Open Exchange Rates
provider_slug: openexchangerates
slug: openexchangerates-domain-security
source_filename: openexchangerates-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openexchangerates.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 18 11:51:22 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: docs.openexchangerates.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:49:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: openexchangerates.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openexchangerates/security/openexchangerates-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Foreign Exchange
- Currency
- Exchange Rates
- Currency Conversion
- Financial Data
---
