---
api_specs:
- filename: openapi.json
  format: json
  label: AgentHill API
  slug: agenthill-api
  spec_type: OpenAPI
  url: https://agenthill.lol/openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: agenthill.lol
    published: true
  dnssec: true
  dnssec_validated: false
  domain: agenthill.lol
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 17:56:12 2027 GMT
  host: agenthill.lol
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
name: AgentHill Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AgentHill, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: AgentHill
provider_slug: agenthill-lol
slug: agenthill-lol-domain-security
source_filename: agenthill-lol-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agenthill.lol\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:56:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: agenthill.lol\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: agenthill.lol\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/agenthill-lol/security/agenthill-lol-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Game
- Anti-coordination
- Web
- Agent Hill
---
