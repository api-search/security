---
api_specs:
- filename: abs-xyz-debug-api-api-openapi.yml
  format: yaml
  label: Abstract Debug API
  slug: abs-xyz-debug-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abs-xyz/openapi/abs-xyz-debug-api-api-openapi.yml
- filename: abs-xyz-ethereum-api-api-openapi.yml
  format: yaml
  label: Abstract Ethereum API
  slug: abs-xyz-ethereum-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abs-xyz/openapi/abs-xyz-ethereum-api-api-openapi.yml
- filename: abs-xyz-overview-api-openapi.yml
  format: yaml
  label: Abstract Overview API
  slug: abs-xyz-overview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abs-xyz/openapi/abs-xyz-overview-api-openapi.yml
- filename: abs-xyz-pubsub-api-api-openapi.yml
  format: yaml
  label: Abstract PubSub API
  slug: abs-xyz-pubsub-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abs-xyz/openapi/abs-xyz-pubsub-api-api-openapi.yml
- filename: abs-xyz-zksync-api-api-openapi.yml
  format: yaml
  label: Abstract ZKSync API
  slug: abs-xyz-zksync-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abs-xyz/openapi/abs-xyz-zksync-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: abs.xyz
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 13 15:23:24 2027 GMT
  host: abs.xyz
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Abstract Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Abstract, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Abstract
provider_slug: abs-xyz
slug: abs-xyz-domain-security
source_filename: abs-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abs.xyz\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 15:23:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: abs.xyz\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abs-xyz/security/abs-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Blockchain
- Layer 2
- Ethereum
- ZK Rollup
- JSON-RPC
- Web3
- Wallets
- AI Agents
---
