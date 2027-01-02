---
api_specs:
- filename: prowl-chat-keys-api-openapi.yml
  format: yaml
  label: Prowl Keys API
  slug: prowl-chat-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prowl-chat/openapi/prowl-chat-keys-api-openapi.yml
- filename: prowl-chat-tools-api-openapi.yml
  format: yaml
  label: Prowl Tools API
  slug: prowl-chat-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prowl-chat/openapi/prowl-chat-tools-api-openapi.yml
- filename: prowl-chat-usage-api-openapi.yml
  format: yaml
  label: Prowl Usage API
  slug: prowl-chat-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prowl-chat/openapi/prowl-chat-usage-api-openapi.yml
- filename: prowl-chat-wallet-api-openapi.yml
  format: yaml
  label: Prowl Wallet API
  slug: prowl-chat-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prowl-chat/openapi/prowl-chat-wallet-api-openapi.yml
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
  domain: prowl.chat
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 21:21:41 2027 GMT
  host: prowl.chat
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
name: Prowl Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prowl, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Prowl
provider_slug: prowl-chat
slug: prowl-chat-domain-security
source_filename: prowl-chat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prowl.chat\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 21:21:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: prowl.chat\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prowl-chat/security/prowl-chat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Market Data
- MCP
- Real-World
---
