---
api_specs:
- filename: btcmarkets-account-apis-api-openapi.yml
  format: yaml
  label: BTC Markets Account APIs API
  slug: btcmarkets-account-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmarkets/openapi/btcmarkets-account-apis-api-openapi.yml
- filename: btcmarkets-batch-order-apis-api-openapi.yml
  format: yaml
  label: BTC Markets Batch Order APIs API
  slug: btcmarkets-batch-order-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmarkets/openapi/btcmarkets-batch-order-apis-api-openapi.yml
- filename: btcmarkets-fund-management-apis-api-openapi.yml
  format: yaml
  label: BTC Markets Fund Management APIs API
  slug: btcmarkets-fund-management-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmarkets/openapi/btcmarkets-fund-management-apis-api-openapi.yml
- filename: btcmarkets-market-data-apis-api-openapi.yml
  format: yaml
  label: BTC Markets Market Data APIs API
  slug: btcmarkets-market-data-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmarkets/openapi/btcmarkets-market-data-apis-api-openapi.yml
- filename: btcmarkets-misc-apis-api-openapi.yml
  format: yaml
  label: BTC Markets Misc APIs API
  slug: btcmarkets-misc-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmarkets/openapi/btcmarkets-misc-apis-api-openapi.yml
- filename: btcmarkets-order-placement-apis-api-openapi.yml
  format: yaml
  label: BTC Markets Order Placement APIs API
  slug: btcmarkets-order-placement-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmarkets/openapi/btcmarkets-order-placement-apis-api-openapi.yml
- filename: btcmarkets-report-apis-api-openapi.yml
  format: yaml
  label: BTC Markets Report APIs API
  slug: btcmarkets-report-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmarkets/openapi/btcmarkets-report-apis-api-openapi.yml
- filename: btcmarkets-trade-apis-api-openapi.yml
  format: yaml
  label: BTC Markets Trade APIs API
  slug: btcmarkets-trade-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmarkets/openapi/btcmarkets-trade-apis-api-openapi.yml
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
  domain: btcmarkets.net
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 24 06:03:24 2027 GMT
  host: www.btcmarkets.net
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 06:03:24 2027 GMT
  host: docs.btcmarkets.net
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 06:03:24 2027 GMT
  host: api.btcmarkets.net
  hsts: null
  https: true
  https_record:
    alpn:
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
name: BTC Markets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BTC Markets, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: BTC Markets
provider_slug: btcmarkets
slug: btcmarkets-domain-security
source_filename: btcmarkets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.btcmarkets.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 06:03:24 2027 GMT\n  hsts: null\n- host: docs.btcmarkets.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 06:03:24 2027 GMT\n  hsts: null\n- host: api.btcmarkets.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 06:03:24 2027 GMT\n  hsts: null\ndomains:\n- domain: btcmarkets.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n\
  \  - facebook\n  - google\n  - microsoft\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/btcmarkets/security/btcmarkets-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Market Data
- Australia
---
