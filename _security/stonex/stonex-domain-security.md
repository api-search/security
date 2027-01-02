---
api_specs:
- filename: stonex-accounts-api-openapi.yml
  format: yaml
  label: StoneX Accounts API
  slug: stonex-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stonex/openapi/stonex-accounts-api-openapi.yml
- filename: stonex-authentication-api-openapi.yml
  format: yaml
  label: StoneX Authentication API
  slug: stonex-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stonex/openapi/stonex-authentication-api-openapi.yml
- filename: stonex-documents-api-openapi.yml
  format: yaml
  label: StoneX Documents API
  slug: stonex-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stonex/openapi/stonex-documents-api-openapi.yml
- filename: stonex-fx-rates-api-openapi.yml
  format: yaml
  label: StoneX FX Rates API
  slug: stonex-fx-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stonex/openapi/stonex-fx-rates-api-openapi.yml
- filename: stonex-payments-api-openapi.yml
  format: yaml
  label: StoneX Payments API
  slug: stonex-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stonex/openapi/stonex-payments-api-openapi.yml
- filename: stonex-trading-api-openapi.yml
  format: yaml
  label: StoneX Trading API
  slug: stonex-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stonex/openapi/stonex-trading-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: stonex.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - postman
hosts:
- cert_expires: Feb 10 00:55:17 2027 GMT
  host: www.stonex.com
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
- cert_expires: Feb  5 02:21:51 2027 GMT
  host: futures-media.stonex.com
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
- cert_expires: Feb  5 02:21:34 2027 GMT
  host: developer.stonex.com
  hsts: true
  hsts_max_age: 31536000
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
name: StoneX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StoneX, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: StoneX
provider_slug: stonex
slug: stonex-domain-security
source_filename: stonex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stonex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:55:17 2027 GMT\n  hsts: null\n- host: futures-media.stonex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 02:21:51 2027 GMT\n  hsts: null\n- host: developer.stonex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 02:21:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stonex.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n\
  \  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stonex/security/stonex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Finance
- Financial Services
- Payments
- Clearing
- Futures
- Trading
- Risk Management
---
