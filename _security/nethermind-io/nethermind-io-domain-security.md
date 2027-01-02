---
api_specs:
- filename: nethermind-io-scans-api-openapi.yml
  format: yaml
  label: Nethermind Scans API
  slug: nethermind-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nethermind-io/openapi/nethermind-io-scans-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nethermind.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Feb  9 22:48:31 2027 GMT
  host: nethermind.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nethermind Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nethermind, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nethermind
provider_slug: nethermind-io
slug: nethermind-io-domain-security
source_filename: nethermind-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nethermind.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 22:48:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nethermind.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nethermind-io/security/nethermind-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Ethereum
- Blockchain
- Smart Contracts
- Security
- Auditing
- Artificial Intelligence
- MCP
---
