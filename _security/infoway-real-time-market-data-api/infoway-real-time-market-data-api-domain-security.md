---
api_specs:
- filename: infoway-real-time-market-data-api-streaming-asyncapi.yml
  format: yaml
  label: Infoway WebSocket Streaming API
  slug: infoway-websocket-streaming-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/infoway-real-time-market-data-api/asyncapi/infoway-real-time-market-data-api-streaming-asyncapi.yml
- filename: infoway-real-time-market-data-api-common-api-openapi.yml
  format: yaml
  label: Infoway Real-time Market Data API Common API
  slug: infoway-real-time-market-data-api-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoway-real-time-market-data-api/openapi/infoway-real-time-market-data-api-common-api-openapi.yml
- filename: infoway-real-time-market-data-api-crypto-api-openapi.yml
  format: yaml
  label: Infoway Real-time Market Data API Crypto API
  slug: infoway-real-time-market-data-api-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoway-real-time-market-data-api/openapi/infoway-real-time-market-data-api-crypto-api-openapi.yml
- filename: infoway-real-time-market-data-api-stock-api-openapi.yml
  format: yaml
  label: Infoway Real-time Market Data API Stock API
  slug: infoway-real-time-market-data-api-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infoway-real-time-market-data-api/openapi/infoway-real-time-market-data-api-stock-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: infoway.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 08:00:24 2027 GMT
  host: www.infoway.io
  hsts: true
  hsts_max_age: 15768000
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
- cert_expires: Feb  5 02:39:13 2027 GMT
  host: docs.infoway.io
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
- cert_expires: Mar 10 08:00:24 2027 GMT
  host: data.infoway.io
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
name: Infoway Real-time Market Data API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infoway Real-time Market Data API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Infoway Real-time Market Data API
provider_slug: infoway-real-time-market-data-api
slug: infoway-real-time-market-data-api-domain-security
source_filename: infoway-real-time-market-data-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.infoway.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 08:00:24 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: docs.infoway.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 02:39:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: data.infoway.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 08:00:24 2027 GMT\n  hsts: null\ndomains:\n- domain: infoway.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infoway-real-time-market-data-api/security/infoway-real-time-market-data-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Stock API
- Forex API
- Crypto API
- Commodities API
- Futures API
- Market Data
- Real-Time Data
- WebSocket
- Financial Data
- Fintech
- Historical Data
- Real-Time
---
