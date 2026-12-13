---
api_specs:
- filename: peer-xyz-openapi-generated.yml
  format: yaml
  label: Peer API
  slug: peer-xyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peer-xyz/openapi/_ae-authored/peer-xyz-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: peer.xyz
  spf: true
hosts:
- cert_expires: Jan  1 07:36:44 2027 GMT
  host: peer.xyz
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Peer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Peer
provider_slug: peer-xyz
slug: peer-xyz-domain-security
source_filename: peer-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peer.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 07:36:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: peer.xyz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peer-xyz/security/peer-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cryptocurrency
- Peer-to-Peer
- Payments
- Finance
- Trading
---
