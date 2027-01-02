---
api_specs:
- filename: cex-io-accounts-api-openapi.yml
  format: yaml
  label: CEX.IO Accounts API
  slug: cex-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cex-io/openapi/cex-io-accounts-api-openapi.yml
- filename: cex-io-fees-api-openapi.yml
  format: yaml
  label: CEX.IO Fees API
  slug: cex-io-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cex-io/openapi/cex-io-fees-api-openapi.yml
- filename: cex-io-funding-api-openapi.yml
  format: yaml
  label: CEX.IO Funding API
  slug: cex-io-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cex-io/openapi/cex-io-funding-api-openapi.yml
- filename: cex-io-history-api-openapi.yml
  format: yaml
  label: CEX.IO History API
  slug: cex-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cex-io/openapi/cex-io-history-api-openapi.yml
- filename: cex-io-market-data-api-openapi.yml
  format: yaml
  label: CEX.IO Market Data API
  slug: cex-io-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cex-io/openapi/cex-io-market-data-api-openapi.yml
- filename: cex-io-orders-api-openapi.yml
  format: yaml
  label: CEX.IO Orders API
  slug: cex-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cex-io/openapi/cex-io-orders-api-openapi.yml
- filename: cex-io-private-api-openapi.yml
  format: yaml
  label: CEX.IO Private API
  slug: cex-io-private-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cex-io/openapi/cex-io-private-api-openapi.yml
- filename: cex-io-public-api-openapi.yml
  format: yaml
  label: CEX.IO Public API
  slug: cex-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cex-io/openapi/cex-io-public-api-openapi.yml
- filename: cex-io-public-market-data-api-openapi.yml
  format: yaml
  label: CEX.IO Public Market Data API
  slug: cex-io-public-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cex-io/openapi/cex-io-public-market-data-api-openapi.yml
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
  domain: cex.io
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - miro
hosts:
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: cex.io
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
- cert_expires: Feb 21 23:59:59 2027 GMT
  host: trade.cex.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CEX.IO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CEX.IO, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CEX.IO
provider_slug: cex-io
slug: cex-io-domain-security
source_filename: cex-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cex.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: trade.cex.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: cex.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - miro\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cex-io/security/cex-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Market Data
- WebSocket
- Financial Services
---
