---
api_specs:
- filename: flashbots-flashbots-auction-mev-share-relay-json-rpc-api-openapi.yml
  format: yaml
  label: Flashbots Auction & MEV Share Relay (JSON RPC) API
  slug: flashbots-flashbots-auction-mev-share-relay-json-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flashbots/openapi/flashbots-flashbots-auction-mev-share-relay-json-rpc-api-openapi.yml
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
  domain: flashbots.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 03:13:41 2027 GMT
  host: www.flashbots.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 21:19:22 2027 GMT
  host: docs.flashbots.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 29 00:02:57 2027 GMT
  host: relay.flashbots.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Flashbots Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flashbots, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Flashbots
provider_slug: flashbots
slug: flashbots-domain-security
source_filename: flashbots-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flashbots.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 03:13:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.flashbots.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 21:19:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: relay.flashbots.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:02:57 2027 GMT\n  hsts: null\ndomains:\n- domain: flashbots.net\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flashbots/security/flashbots-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- MEV
- Ethereum
- Blockchain
- JSON-RPC
- Relay
- MEV-Boost
- MEV-Share
- Flashbots Protect
- SUAVE
- Block Builders
- Validator
---
