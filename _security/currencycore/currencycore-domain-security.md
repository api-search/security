---
api_specs:
- filename: currencycore-ai-api-openapi.yml
  format: yaml
  label: CurrencyCore AI API
  slug: currencycore-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-ai-api-openapi.yml
- filename: currencycore-analytics-api-openapi.yml
  format: yaml
  label: CurrencyCore Analytics API
  slug: currencycore-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-analytics-api-openapi.yml
- filename: currencycore-conversion-api-openapi.yml
  format: yaml
  label: CurrencyCore Conversion API
  slug: currencycore-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-conversion-api-openapi.yml
- filename: currencycore-currencycore-api-openapi.yml
  format: yaml
  label: CurrencyCore Currency Core API
  slug: currencycore-currencycore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-currencycore-api-openapi.yml
- filename: currencycore-history-api-openapi.yml
  format: yaml
  label: CurrencyCore History API
  slug: currencycore-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-history-api-openapi.yml
- filename: currencycore-purchasing-power-parity-api-openapi.yml
  format: yaml
  label: CurrencyCore Purchasing power parity API
  slug: currencycore-purchasing-power-parity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-purchasing-power-parity-api-openapi.yml
- filename: currencycore-rates-api-openapi.yml
  format: yaml
  label: CurrencyCore Rates API
  slug: currencycore-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-rates-api-openapi.yml
- filename: currencycore-reference-data-api-openapi.yml
  format: yaml
  label: CurrencyCore Reference data API
  slug: currencycore-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-reference-data-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: currency-core.com
  spf: true
hosts:
- cert_expires: Feb 26 22:24:27 2027 GMT
  host: currency-core.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 26 13:08:05 2027 GMT
  host: api.currency-core.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CurrencyCore Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CurrencyCore, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: CurrencyCore
provider_slug: currencycore
slug: currencycore-domain-security
source_filename: currencycore-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: currency-core.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 22:24:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.currency-core.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 13:08:05 2027 GMT\n  hsts: false\ndomains:\n- domain: currency-core.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/currencycore/security/currencycore-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Currency
- Exchange
- Analytics
---
