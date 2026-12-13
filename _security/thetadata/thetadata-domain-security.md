---
api_specs:
- filename: thetadata-streaming-asyncapi.yml
  format: yaml
  label: ThetaData Streaming WebSocket API
  slug: thetadata-streaming-websocket-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/thetadata/asyncapi/thetadata-streaming-asyncapi.yml
- filename: thetadata-calendar-api-openapi.yml
  format: yaml
  label: ThetaData Calendar API
  slug: thetadata-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thetadata/openapi/thetadata-calendar-api-openapi.yml
- filename: thetadata-index-api-openapi.yml
  format: yaml
  label: ThetaData Index API
  slug: thetadata-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thetadata/openapi/thetadata-index-api-openapi.yml
- filename: thetadata-interest-rate-api-openapi.yml
  format: yaml
  label: ThetaData Interest Rate API
  slug: thetadata-interest-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thetadata/openapi/thetadata-interest-rate-api-openapi.yml
- filename: thetadata-option-api-openapi.yml
  format: yaml
  label: ThetaData Option API
  slug: thetadata-option-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thetadata/openapi/thetadata-option-api-openapi.yml
- filename: thetadata-stock-api-openapi.yml
  format: yaml
  label: ThetaData Stock API
  slug: thetadata-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thetadata/openapi/thetadata-stock-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: thetadata.net
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: true
  domain: thetadata.us
  spf: false
hosts:
- cert_expires: Jan 28 00:47:02 2027 GMT
  host: thetadata.net
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 16 01:19:09 2027 GMT
  host: docs.thetadata.us
  hsts: false
  https: true
  tls_version: TLSv1.3
- host: 127.0.0.1
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ThetaData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ThetaData, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ThetaData
provider_slug: thetadata
slug: thetadata-domain-security
source_filename: thetadata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thetadata.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 00:47:02 2027 GMT\n  hsts: false\n- host: docs.thetadata.us\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 01:19:09 2027 GMT\n  hsts: false\n- host: 127.0.0.1\n  https: false\ndomains:\n- domain: thetadata.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: thetadata.us\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thetadata/security/thetadata-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Finance
- Market Data
- Options
- Stocks
- Indices
- Real-Time
- Historical Data
- Trading
---
