---
api_specs:
- filename: jetapi-io-openapi-from-postman.yml
  format: yaml
  label: JetAPI Messaging API
  slug: jetapi-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jetapi-io/openapi/_ae-authored/jetapi-io-openapi-from-postman.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jetapi.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 12 14:31:28 2027 GMT
  host: jetapi.io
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
name: JetAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JetAPI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: JetAPI
provider_slug: jetapi-io
slug: jetapi-io-domain-security
source_filename: jetapi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jetapi.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 14:31:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: jetapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jetapi-io/security/jetapi-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Messaging
- WhatsApp
- Telegram
- SMS
- Chatbots
- Webhook
- MCP
- CRM Integration
---
