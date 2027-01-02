---
api_specs:
- filename: currencybeacon-conversion-api-openapi.yml
  format: yaml
  label: CurrencyBeacon Conversion API
  slug: currencybeacon-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencybeacon/openapi/currencybeacon-conversion-api-openapi.yml
- filename: currencybeacon-currencies-api-openapi.yml
  format: yaml
  label: CurrencyBeacon Currencies API
  slug: currencybeacon-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencybeacon/openapi/currencybeacon-currencies-api-openapi.yml
- filename: currencybeacon-rates-api-openapi.yml
  format: yaml
  label: CurrencyBeacon Rates API
  slug: currencybeacon-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencybeacon/openapi/currencybeacon-rates-api-openapi.yml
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
  domain: currencybeacon.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 09:24:09 2027 GMT
  host: currencybeacon.com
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
- cert_expires: Feb 25 09:24:09 2027 GMT
  host: api.currencybeacon.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CurrencyBeacon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CurrencyBeacon, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: CurrencyBeacon
provider_slug: currencybeacon
slug: currencybeacon-domain-security
source_filename: currencybeacon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: currencybeacon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 09:24:09 2027 GMT\n  hsts: false\n- host: api.currencybeacon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 09:24:09 2027 GMT\n  hsts: false\ndomains:\n- domain: currencybeacon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/currencybeacon/security/currencybeacon-domain-security.yml
summary_line: TLSv1.3
tags:
- Currency
- Exchange Rates
- Foreign Exchange
- Cryptocurrency
- Financial Data
- Historical Rates
- Currency Conversion
---
