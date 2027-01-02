---
api_specs:
- filename: exchangerate-api-enriched-data-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Enriched Data API
  slug: exchangerate-api-enriched-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-enriched-data-api-openapi.yml
- filename: exchangerate-api-historical-rates-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Historical Rates API
  slug: exchangerate-api-historical-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-historical-rates-api-openapi.yml
- filename: exchangerate-api-latest-rates-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Latest Rates API
  slug: exchangerate-api-latest-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-latest-rates-api-openapi.yml
- filename: exchangerate-api-open-access-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Open Access API
  slug: exchangerate-api-open-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-open-access-api-openapi.yml
- filename: exchangerate-api-pair-conversion-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Pair Conversion API
  slug: exchangerate-api-pair-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-pair-conversion-api-openapi.yml
- filename: exchangerate-api-quota-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Quota API
  slug: exchangerate-api-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-quota-api-openapi.yml
- filename: exchangerate-api-supported-codes-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Supported Codes API
  slug: exchangerate-api-supported-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-supported-codes-api-openapi.yml
- filename: exchangerate-api-account-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Account API
  slug: exchangerate-api-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-account-api-openapi.yml
- filename: exchangerate-api-currencies-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Currencies API
  slug: exchangerate-api-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-currencies-api-openapi.yml
- filename: exchangerate-api-latest-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Latest API
  slug: exchangerate-api-latest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-latest-api-openapi.yml
- filename: exchangerate-api-exchange-rates-api-openapi.yml
  format: yaml
  label: ExchangeRate-API Exchange Rates API
  slug: exchangerate-api-exchange-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exchangerate-api/openapi/exchangerate-api-exchange-rates-api-openapi.yml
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
  domain: exchangerate-api.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 21:02:07 2027 GMT
  host: www.exchangerate-api.com
  hsts: false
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
- cert_expires: Feb  8 21:02:07 2027 GMT
  host: v6.exchangerate-api.com
  hsts: false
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
- cert_expires: Feb 22 13:09:58 2027 GMT
  host: api.exchangerate-api.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ExchangeRate-API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ExchangeRate-API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ExchangeRate-API
provider_slug: exchangerate-api
slug: exchangerate-api-domain-security
source_filename: exchangerate-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.exchangerate-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:02:07 2027 GMT\n  hsts: false\n- host: v6.exchangerate-api.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:02:07 2027 GMT\n  hsts: false\n- host: api.exchangerate-api.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 13:09:58 2027 GMT\n  hsts: false\ndomains:\n- domain: exchangerate-api.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exchangerate-api/security/exchangerate-api-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Foreign Exchange
- Financial Data
- Currency Conversion
- Public APIs
- Forex Data
- E-Commerce
- Dashboards
- Spreadsheets
---
