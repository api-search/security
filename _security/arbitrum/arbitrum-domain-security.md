---
api_specs:
- filename: arbitrum-asyncapi.yml
  format: yaml
  label: Arbitrum One JSON-RPC
  slug: one-rpc
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/arbitrum/refs/heads/main/asyncapi/arbitrum-asyncapi.yml
- filename: arbitrum-asyncapi.yml
  format: yaml
  label: Arbitrum Nova JSON-RPC
  slug: nova-rpc
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/arbitrum/refs/heads/main/asyncapi/arbitrum-asyncapi.yml
- filename: arbitrum-asyncapi.yml
  format: yaml
  label: Arbitrum Sepolia JSON-RPC
  slug: sepolia-rpc
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/arbitrum/refs/heads/main/asyncapi/arbitrum-asyncapi.yml
- filename: arbitrum-json-rpc-api-openapi.yml
  format: yaml
  label: Arbitrum JSON-RPC API
  slug: arbitrum-json-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbitrum/openapi/arbitrum-json-rpc-api-openapi.yml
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
  domain: arbitrum.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 11:43:52 2027 GMT
  host: arbitrum.io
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
- cert_expires: Jan 27 13:29:07 2027 GMT
  host: portal.arbitrum.io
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
- cert_expires: Jan 27 19:10:36 2027 GMT
  host: docs.arbitrum.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Arbitrum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arbitrum, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Arbitrum
provider_slug: arbitrum
slug: arbitrum-domain-security
source_filename: arbitrum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: arbitrum.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 11:43:52 2027 GMT\n  hsts: null\n- host: portal.arbitrum.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 13:29:07 2027 GMT\n  hsts: null\n- host: docs.arbitrum.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:10:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: arbitrum.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arbitrum/security/arbitrum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Layer 2
- Ethereum
- Rollup
- JSON-RPC
- Stylus
- Nitro
- Orbit
- Bridge
- Arbitrum
- Real-Time
---
