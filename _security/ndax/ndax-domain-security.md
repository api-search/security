---
api_specs:
- filename: ndax-accounts-api-openapi.yml
  format: yaml
  label: NDAX Accounts API
  slug: ndax-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ndax/openapi/ndax-accounts-api-openapi.yml
- filename: ndax-instruments-api-openapi.yml
  format: yaml
  label: NDAX Instruments API
  slug: ndax-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ndax/openapi/ndax-instruments-api-openapi.yml
- filename: ndax-miscellaneous-api-openapi.yml
  format: yaml
  label: NDAX Miscellaneous API
  slug: ndax-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ndax/openapi/ndax-miscellaneous-api-openapi.yml
- filename: ndax-oms-orders-api-openapi.yml
  format: yaml
  label: NDAX OMS Orders API
  slug: ndax-oms-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ndax/openapi/ndax-oms-orders-api-openapi.yml
- filename: ndax-products-api-openapi.yml
  format: yaml
  label: NDAX Products API
  slug: ndax-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ndax/openapi/ndax-products-api-openapi.yml
- filename: ndax-tickets-api-openapi.yml
  format: yaml
  label: NDAX Tickets API
  slug: ndax-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ndax/openapi/ndax-tickets-api-openapi.yml
- filename: ndax-trades-api-openapi.yml
  format: yaml
  label: NDAX Trades API
  slug: ndax-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ndax/openapi/ndax-trades-api-openapi.yml
- filename: ndax-users-api-openapi.yml
  format: yaml
  label: NDAX Users API
  slug: ndax-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ndax/openapi/ndax-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: ndax.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - postman
hosts:
- cert_expires: Mar  3 02:18:24 2027 GMT
  host: ndax.io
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
- cert_expires: Feb 14 04:37:20 2027 GMT
  host: apidoc.ndax.io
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
- cert_expires: Feb 14 04:37:20 2027 GMT
  host: api.ndax.io
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NDAX Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NDAX, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: NDAX
provider_slug: ndax
slug: ndax-domain-security
source_filename: ndax-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ndax.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:18:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidoc.ndax.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 04:37:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.ndax.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 04:37:20 2027 GMT\n  hsts: null\ndomains:\n- domain: ndax.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n\
  \  - ahrefs\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ndax/security/ndax-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Market Data
- WebSocket
- Canada
---
