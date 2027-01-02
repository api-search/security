---
api_specs:
- filename: marginpad-io-calculators-api-openapi.yml
  format: yaml
  label: MarginPad Calculators API
  slug: marginpad-io-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginpad-io/openapi/marginpad-io-calculators-api-openapi.yml
- filename: marginpad-io-derivatives-api-openapi.yml
  format: yaml
  label: MarginPad Derivatives API
  slug: marginpad-io-derivatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginpad-io/openapi/marginpad-io-derivatives-api-openapi.yml
- filename: marginpad-io-macro-api-openapi.yml
  format: yaml
  label: MarginPad Macro API
  slug: marginpad-io-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginpad-io/openapi/marginpad-io-macro-api-openapi.yml
- filename: marginpad-io-market-data-api-openapi.yml
  format: yaml
  label: MarginPad Market data API
  slug: marginpad-io-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginpad-io/openapi/marginpad-io-market-data-api-openapi.yml
- filename: marginpad-io-meta-api-openapi.yml
  format: yaml
  label: MarginPad Meta API
  slug: marginpad-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginpad-io/openapi/marginpad-io-meta-api-openapi.yml
- filename: marginpad-io-order-book-api-openapi.yml
  format: yaml
  label: MarginPad Order book API
  slug: marginpad-io-order-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginpad-io/openapi/marginpad-io-order-book-api-openapi.yml
- filename: marginpad-io-paper-trading-api-openapi.yml
  format: yaml
  label: MarginPad Paper trading API
  slug: marginpad-io-paper-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginpad-io/openapi/marginpad-io-paper-trading-api-openapi.yml
- filename: marginpad-io-plans-api-openapi.yml
  format: yaml
  label: MarginPad Plans API
  slug: marginpad-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginpad-io/openapi/marginpad-io-plans-api-openapi.yml
- filename: marginpad-io-regional-quotes-api-openapi.yml
  format: yaml
  label: MarginPad Regional quotes API
  slug: marginpad-io-regional-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginpad-io/openapi/marginpad-io-regional-quotes-api-openapi.yml
- filename: marginpad-io-screener-api-openapi.yml
  format: yaml
  label: MarginPad Screener API
  slug: marginpad-io-screener-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/marginpad-io/openapi/marginpad-io-screener-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: marginpad.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 18:11:58 2027 GMT
  host: marginpad.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MarginPad Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MarginPad, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MarginPad
provider_slug: marginpad-io
slug: marginpad-io-domain-security
source_filename: marginpad-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: marginpad.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:11:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: marginpad.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/marginpad-io/security/marginpad-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Trading
- Education
- Paper Trading
---
