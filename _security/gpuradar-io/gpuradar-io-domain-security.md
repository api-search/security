---
api_specs:
- filename: gpuradar-io-account-api-openapi.yml
  format: yaml
  label: GPU Radar Account API
  slug: gpuradar-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpuradar-io/openapi/gpuradar-io-account-api-openapi.yml
- filename: gpuradar-io-games-api-openapi.yml
  format: yaml
  label: GPU Radar Games API
  slug: gpuradar-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpuradar-io/openapi/gpuradar-io-games-api-openapi.yml
- filename: gpuradar-io-gpus-api-openapi.yml
  format: yaml
  label: GPU Radar GPUs API
  slug: gpuradar-io-gpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpuradar-io/openapi/gpuradar-io-gpus-api-openapi.yml
- filename: gpuradar-io-offers-api-openapi.yml
  format: yaml
  label: GPU Radar Offers API
  slug: gpuradar-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gpuradar-io/openapi/gpuradar-io-offers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gpuradar.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 14:59:04 2027 GMT
  host: gpuradar.io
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GPU Radar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GPU Radar, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GPU Radar
provider_slug: gpuradar-io
slug: gpuradar-io-domain-security
source_filename: gpuradar-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gpuradar.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:59:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: gpuradar.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gpuradar-io/security/gpuradar-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- GPU
- Graphics Cards
- Price Comparison
- Price Tracking
- E-Commerce
- Hardware
- MCP
- Webhook
- Price Alerts
---
