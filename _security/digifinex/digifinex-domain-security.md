---
api_specs:
- filename: digifinex-account-api-openapi.yml
  format: yaml
  label: DigiFinex Account API
  slug: digifinex-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifinex/openapi/digifinex-account-api-openapi.yml
- filename: digifinex-copy-trading-api-openapi.yml
  format: yaml
  label: DigiFinex Copy Trading API
  slug: digifinex-copy-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifinex/openapi/digifinex-copy-trading-api-openapi.yml
- filename: digifinex-margin-api-openapi.yml
  format: yaml
  label: DigiFinex Margin API
  slug: digifinex-margin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifinex/openapi/digifinex-margin-api-openapi.yml
- filename: digifinex-market-data-api-openapi.yml
  format: yaml
  label: DigiFinex Market Data API
  slug: digifinex-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifinex/openapi/digifinex-market-data-api-openapi.yml
- filename: digifinex-orders-api-openapi.yml
  format: yaml
  label: DigiFinex Orders API
  slug: digifinex-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifinex/openapi/digifinex-orders-api-openapi.yml
- filename: digifinex-trading-api-openapi.yml
  format: yaml
  label: DigiFinex Trading API
  slug: digifinex-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifinex/openapi/digifinex-trading-api-openapi.yml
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
  dnssec_validated: true
  domain: digifinex.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 25 08:54:34 2027 GMT
  host: www.digifinex.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 25 08:54:34 2027 GMT
  host: docs.digifinex.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 25 08:54:34 2027 GMT
  host: openapi.digifinex.com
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
name: DigiFinex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DigiFinex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: DigiFinex
provider_slug: digifinex
slug: digifinex-domain-security
source_filename: digifinex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.digifinex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:54:34 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.digifinex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:54:34 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: openapi.digifinex.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 08:54:34 2027 GMT\n  hsts: null\ndomains:\n- domain: digifinex.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/digifinex/security/digifinex-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Derivatives
- WebSocket
---
