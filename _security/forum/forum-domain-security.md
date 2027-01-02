---
api_specs:
- filename: forum-account-api-openapi.yml
  format: yaml
  label: Forum Account API
  slug: forum-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forum/openapi/forum-account-api-openapi.yml
- filename: forum-exchange-api-openapi.yml
  format: yaml
  label: Forum Exchange API
  slug: forum-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forum/openapi/forum-exchange-api-openapi.yml
- filename: forum-fills-api-openapi.yml
  format: yaml
  label: Forum Fills API
  slug: forum-fills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forum/openapi/forum-fills-api-openapi.yml
- filename: forum-funding-api-openapi.yml
  format: yaml
  label: Forum Funding API
  slug: forum-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forum/openapi/forum-funding-api-openapi.yml
- filename: forum-indices-api-openapi.yml
  format: yaml
  label: Forum Indices API
  slug: forum-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forum/openapi/forum-indices-api-openapi.yml
- filename: forum-market-data-api-openapi.yml
  format: yaml
  label: Forum Market Data API
  slug: forum-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forum/openapi/forum-market-data-api-openapi.yml
- filename: forum-markets-api-openapi.yml
  format: yaml
  label: Forum Markets API
  slug: forum-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forum/openapi/forum-markets-api-openapi.yml
- filename: forum-orders-api-openapi.yml
  format: yaml
  label: Forum Orders API
  slug: forum-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forum/openapi/forum-orders-api-openapi.yml
- filename: forum-positions-api-openapi.yml
  format: yaml
  label: Forum Positions API
  slug: forum-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forum/openapi/forum-positions-api-openapi.yml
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
  domain: forum.market
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar  7 20:36:44 2027 GMT
  host: www.forum.market
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 20 23:30:42 2027 GMT
  host: docs.forum.market
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  6 23:59:59 2027 GMT
  host: api.forum.market
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Forum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Forum, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Forum
provider_slug: forum
slug: forum-domain-security
source_filename: forum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.forum.market\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 20:36:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.forum.market\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 23:30:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.forum.market\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: forum.market\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forum/security/forum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Trading
- Exchange
- Perpetual Futures
- Market Data
- Attention Economy
- Fintech
- WebSocket
- Real-Time
---
