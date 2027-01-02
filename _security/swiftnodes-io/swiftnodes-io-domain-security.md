---
api_specs:
- filename: swiftnodes-io-openapi-generated.yml
  format: yaml
  label: SwiftNodes API
  slug: swiftnodes-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swiftnodes-io/openapi/_ae-authored/swiftnodes-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: swiftnodes.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - twilio
hosts:
- cert_expires: Mar  3 23:33:57 2027 GMT
  host: swiftnodes.io
  hsts: true
  hsts_max_age: 2592000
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
- cert_expires: Mar  1 14:32:11 2027 GMT
  host: rpc.swiftnodes.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SwiftNodes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SwiftNodes, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SwiftNodes
provider_slug: swiftnodes-io
slug: swiftnodes-io-domain-security
source_filename: swiftnodes-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swiftnodes.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:33:57 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: rpc.swiftnodes.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 14:32:11 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: swiftnodes.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swiftnodes-io/security/swiftnodes-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Blockchain
- RPC
- Multi-Chain
- Cloud
---
