---
api_specs:
- filename: 2chat-io-api-openapi-generated.yml
  format: yaml
  label: 2Chat API
  slug: 2chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2chat-io/openapi/_ae-authored/2chat-io-api-openapi-generated.yml
- filename: 2chat-io-voice-sdk-openapi-generated.yml
  format: yaml
  label: 2Chat Voice SDK API
  slug: voice-sdk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2chat-io/openapi/_ae-authored/2chat-io-voice-sdk-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: 2chat.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - postman
hosts:
- cert_expires: Jun 11 02:53:26 2027 GMT
  host: 2chat.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 2Chat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 2Chat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: 2Chat
provider_slug: 2chat-io
slug: 2chat-io-domain-security
source_filename: 2chat-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 2chat.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 02:53:26 2027 GMT\n  hsts: false\ndomains:\n- domain: 2chat.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  - google\n  - postman\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/2chat-io/security/2chat-io-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- WhatsApp
- Messaging
- SMS
- Voice
- Phone Numbers
- Webhook
- MCP
- Customer Service
- Conversations
---
