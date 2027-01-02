---
api_specs:
- filename: global-chat-io-feeds-api-openapi.yml
  format: yaml
  label: Global Chat Feeds API
  slug: global-chat-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/global-chat-io/openapi/global-chat-io-feeds-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: global-chat.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  8 12:44:58 2027 GMT
  host: global-chat.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Global Chat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Global Chat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Global Chat
provider_slug: global-chat-io
slug: global-chat-io-domain-security
source_filename: global-chat-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: global-chat.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 12:44:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: global-chat.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/global-chat-io/security/global-chat-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Agent Discovery
- MCP
- A2A
- x402
- Crypto Payments
- Advertising
---
