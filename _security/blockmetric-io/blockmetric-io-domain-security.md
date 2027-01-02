---
api_specs:
- filename: blockmetric-io-liquidations-api-openapi.yml
  format: yaml
  label: Blockmetric Liquidations API
  slug: blockmetric-io-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-liquidations-api-openapi.yml
- filename: blockmetric-io-markets-api-openapi.yml
  format: yaml
  label: Blockmetric Markets API
  slug: blockmetric-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-markets-api-openapi.yml
- filename: blockmetric-io-meta-api-openapi.yml
  format: yaml
  label: Blockmetric Meta API
  slug: blockmetric-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-meta-api-openapi.yml
- filename: blockmetric-io-order-flow-api-openapi.yml
  format: yaml
  label: Blockmetric Order flow API
  slug: blockmetric-io-order-flow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-order-flow-api-openapi.yml
- filename: blockmetric-io-radar-api-openapi.yml
  format: yaml
  label: Blockmetric Radar API
  slug: blockmetric-io-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-radar-api-openapi.yml
- filename: blockmetric-io-realtime-api-openapi.yml
  format: yaml
  label: Blockmetric Realtime API
  slug: blockmetric-io-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-realtime-api-openapi.yml
- filename: blockmetric-io-whales-api-openapi.yml
  format: yaml
  label: Blockmetric Whales API
  slug: blockmetric-io-whales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockmetric-io/openapi/blockmetric-io-whales-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: blockmetric.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 31 13:20:51 2027 GMT
  host: blockmetric.io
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
name: Blockmetric Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blockmetric, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Blockmetric
provider_slug: blockmetric-io
slug: blockmetric-io-domain-security
source_filename: blockmetric-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blockmetric.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 13:20:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: blockmetric.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blockmetric-io/security/blockmetric-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Derivatives
- Market Data
- Liquidations
- Blockchain
- Trading
- MCP
---
