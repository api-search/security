---
api_specs:
- filename: sei-abci-api-openapi.yml
  format: yaml
  label: Sei ABCI API
  slug: sei-abci-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sei/openapi/sei-abci-api-openapi.yml
- filename: sei-events-api-openapi.yml
  format: yaml
  label: Sei Events API
  slug: sei-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sei/openapi/sei-events-api-openapi.yml
- filename: sei-evidence-api-openapi.yml
  format: yaml
  label: Sei Evidence API
  slug: sei-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sei/openapi/sei-evidence-api-openapi.yml
- filename: sei-info-api-openapi.yml
  format: yaml
  label: Sei Info API
  slug: sei-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sei/openapi/sei-info-api-openapi.yml
- filename: sei-query-api-openapi.yml
  format: yaml
  label: Sei Query API
  slug: sei-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sei/openapi/sei-query-api-openapi.yml
- filename: sei-service-api-openapi.yml
  format: yaml
  label: Sei Service API
  slug: sei-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sei/openapi/sei-service-api-openapi.yml
- filename: sei-tx-api-openapi.yml
  format: yaml
  label: Sei Tx API
  slug: sei-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sei/openapi/sei-tx-api-openapi.yml
- filename: sei-unsafe-api-openapi.yml
  format: yaml
  label: Sei Unsafe API
  slug: sei-unsafe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sei/openapi/sei-unsafe-api-openapi.yml
- filename: sei-websocket-api-openapi.yml
  format: yaml
  label: Sei Websocket API
  slug: sei-websocket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sei/openapi/sei-websocket-api-openapi.yml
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
  domain: sei.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: sei-apis.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 23 06:22:50 2027 GMT
  host: sei.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 14:02:05 2027 GMT
  host: docs.sei.io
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
- cert_expires: Feb 11 21:16:00 2027 GMT
  host: evm-rpc.sei-apis.com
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
name: Sei Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sei, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sei
provider_slug: sei
slug: sei-domain-security
source_filename: sei-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sei.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 06:22:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sei.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 14:02:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: evm-rpc.sei-apis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 21:16:00 2027 GMT\n  hsts: null\ndomains:\n- domain: sei.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: sei-apis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sei/security/sei-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- Layer 1
- EVM
- DeFi
- Decentralized Exchange
- Trading
- Cosmos
- Web3
---
