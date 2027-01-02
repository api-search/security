---
api_specs:
- filename: callchatsyn-com-answer-api-openapi.yml
  format: yaml
  label: CallChatSyn Answer API
  slug: callchatsyn-com-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callchatsyn-com/openapi/callchatsyn-com-answer-api-openapi.yml
- filename: callchatsyn-com-bookings-api-openapi.yml
  format: yaml
  label: CallChatSyn Bookings API
  slug: callchatsyn-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callchatsyn-com/openapi/callchatsyn-com-bookings-api-openapi.yml
- filename: callchatsyn-com-slots-api-openapi.yml
  format: yaml
  label: CallChatSyn Slots API
  slug: callchatsyn-com-slots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callchatsyn-com/openapi/callchatsyn-com-slots-api-openapi.yml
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
  domain: callchatsyn.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 15 19:03:40 2027 GMT
  host: callchatsyn.com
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
name: CallChatSyn Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CallChatSyn, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CallChatSyn
provider_slug: callchatsyn-com
slug: callchatsyn-com-domain-security
source_filename: callchatsyn-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: callchatsyn.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 19:03:40 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: callchatsyn.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/callchatsyn-com/security/callchatsyn-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Receptionist
- Answering Service
- Voice AI
- Appointment Booking
- Chatbots
- WhatsApp
- Small Business
- MCP
---
