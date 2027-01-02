---
api_specs:
- filename: fastforex-admin-api-openapi.yml
  format: yaml
  label: FastForex Admin API
  slug: fastforex-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastforex/openapi/fastforex-admin-api-openapi.yml
- filename: fastforex-crypto-api-openapi.yml
  format: yaml
  label: FastForex Crypto API
  slug: fastforex-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastforex/openapi/fastforex-crypto-api-openapi.yml
- filename: fastforex-currency-api-openapi.yml
  format: yaml
  label: FastForex Currency API
  slug: fastforex-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastforex/openapi/fastforex-currency-api-openapi.yml
- filename: fastforex-fx-api-openapi.yml
  format: yaml
  label: FastForex Fx API
  slug: fastforex-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastforex/openapi/fastforex-fx-api-openapi.yml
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
  domain: fastforex.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jan 26 12:22:59 2027 GMT
  host: www.fastforex.io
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
- cert_expires: Feb 10 00:01:11 2027 GMT
  host: api.fastforex.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 13:07:44 2027 GMT
  host: api.beta.fastforex.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: FastForex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FastForex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: FastForex
provider_slug: fastforex
slug: fastforex-domain-security
source_filename: fastforex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fastforex.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:22:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.fastforex.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:01:11 2027 GMT\n  hsts: null\n- host: api.beta.fastforex.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 13:07:44 2027 GMT\n  hsts: null\ndomains:\n- domain: fastforex.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fastforex/security/fastforex-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Foreign Exchange
- Financial Data
- Exchange Rates
- Cryptocurrency
- FX Trading
- Historical Data
- Real-Time Data
---
