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
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: swiftnodes.io
  spf: true
hosts:
- cert_expires: Jan  3 19:09:16 2027 GMT
  host: swiftnodes.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SwiftNodes Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SwiftNodes, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SwiftNodes
provider_slug: swiftnodes-io
slug: swiftnodes-io-domain-security
source_filename: swiftnodes-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swiftnodes.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 19:09:16 2027 GMT\n  hsts: false\ndomains:\n- domain: swiftnodes.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swiftnodes-io/security/swiftnodes-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Blockchain
- RPC
- Multi-Chain
- Cloud
---
