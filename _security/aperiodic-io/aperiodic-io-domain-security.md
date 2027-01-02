---
api_specs:
- filename: aperiodic-io-live-feed-asyncapi.yml
  format: yaml
  label: Aperiodic Live Feed
  slug: aperiodic-live-feed
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/aperiodic-io/asyncapi/aperiodic-io-live-feed-asyncapi.yml
- filename: aperiodic-io-derivatives-api-openapi.yml
  format: yaml
  label: Aperiodic Derivatives API
  slug: aperiodic-io-derivatives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-derivatives-api-openapi.yml
- filename: aperiodic-io-indices-api-openapi.yml
  format: yaml
  label: Aperiodic Indices API
  slug: aperiodic-io-indices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-indices-api-openapi.yml
- filename: aperiodic-io-l1-top-of-book-api-openapi.yml
  format: yaml
  label: Aperiodic L1 (Top of Book) API
  slug: aperiodic-io-l1-top-of-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-l1-top-of-book-api-openapi.yml
- filename: aperiodic-io-l2-order-book-api-openapi.yml
  format: yaml
  label: Aperiodic L2 (Order Book) API
  slug: aperiodic-io-l2-order-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-l2-order-book-api-openapi.yml
- filename: aperiodic-io-market-data-api-openapi.yml
  format: yaml
  label: Aperiodic Market Data API
  slug: aperiodic-io-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-market-data-api-openapi.yml
- filename: aperiodic-io-metadata-api-openapi.yml
  format: yaml
  label: Aperiodic Metadata API
  slug: aperiodic-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-metadata-api-openapi.yml
- filename: aperiodic-io-trades-api-openapi.yml
  format: yaml
  label: Aperiodic Trades API
  slug: aperiodic-io-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aperiodic-io/openapi/aperiodic-io-trades-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: aperiodic.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 21 16:03:50 2027 GMT
  host: aperiodic.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Aperiodic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aperiodic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aperiodic
provider_slug: aperiodic-io
slug: aperiodic-io-domain-security
source_filename: aperiodic-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aperiodic.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 16:03:50 2027 GMT\n  hsts: false\ndomains:\n- domain: aperiodic.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aperiodic-io/security/aperiodic-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Market Data
- Cryptocurrency
- Tokenized Assets
- Derivatives
- Market Microstructure
- Financial Data
- MCP
---
