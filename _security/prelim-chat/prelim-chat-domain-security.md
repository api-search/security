---
api_specs:
- filename: prelim-chat-openapi-generated.yml
  format: yaml
  label: Prelim API
  slug: prelim-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prelim-chat/openapi/_ae-authored/prelim-chat-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: prelim.chat
  spf: true
hosts:
- cert_expires: Feb  9 07:46:24 2027 GMT
  host: prelim.chat
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Prelim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Prelim, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Prelim
provider_slug: prelim-chat
slug: prelim-chat-domain-security
source_filename: prelim-chat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prelim.chat\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 07:46:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: prelim.chat\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prelim-chat/security/prelim-chat-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Job Matching
- Resume Builder
- Privacy Focus
- AI Chat
---
