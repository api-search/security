---
api_specs:
- filename: bota-chat-com-openapi-generated.yml
  format: yaml
  label: Bota API
  slug: bota-chat-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bota-chat-com/openapi/_ae-authored/bota-chat-com-openapi-generated.yml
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
  domain: bota-chat.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 23 09:57:49 2027 GMT
  host: bota-chat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 12:22:46 2027 GMT
  host: www.bota-chat.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 18 12:22:46 2027 GMT
  host: mcp.bota-chat.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Bota Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bota, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bota
provider_slug: bota-chat-com
slug: bota-chat-com-domain-security
source_filename: bota-chat-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bota-chat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 09:57:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.bota-chat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 12:22:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.bota-chat.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 12:22:46 2027 GMT\n  hsts: null\ndomains:\n- domain: bota-chat.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bota-chat-com/security/bota-chat-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Car Rental
- AI Automation
- WhatsApp
- Voice Calls
- Booking Engine
- Conversational AI
- Omnichannel
---
