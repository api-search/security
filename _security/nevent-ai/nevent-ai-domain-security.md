---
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
      - h3
      target: nevent.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: nevent.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
hosts:
- cert_expires: May 24 12:00:14 2027 GMT
  host: nevent.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 16 17:22:42 2027 GMT
  host: help.nevent.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nevent Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nevent, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: Nevent
provider_slug: nevent-ai
slug: nevent-ai-domain-security
source_filename: nevent-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nevent.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 12:00:14 2027 GMT\n  hsts: false\n- host: help.nevent.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 17:22:42 2027 GMT\n  hsts: false\ndomains:\n- domain: nevent.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: nevent.ai\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/nevent-ai/security/nevent-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Event Marketing
- CRM
- Email Marketing
- SMS
- AI Chatbot
- Audience Insights
---
