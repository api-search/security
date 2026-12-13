---
api_specs:
- filename: lorikeet-tools-api-openapi.yml
  format: yaml
  label: Lorikeet Tools API
  slug: lorikeet-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lorikeet/openapi/lorikeet-tools-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: lorikeet.ai
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: lorikeetcx.ai
  spf: true
hosts:
- cert_expires: Feb 12 10:53:05 2027 GMT
  host: lorikeet.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 19:17:32 2027 GMT
  host: docs.lorikeetcx.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  6 02:35:21 2027 GMT
  host: www.lorikeet.tools
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lorikeet AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lorikeet AI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lorikeet AI
provider_slug: lorikeet
slug: lorikeet-domain-security
source_filename: lorikeet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lorikeet.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:53:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.lorikeetcx.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:17:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.lorikeet.tools\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 02:35:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: lorikeet.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: lorikeetcx.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lorikeet/security/lorikeet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Customer Service
- AI Agents
- Support Automation
- Workflows
- Help Desk
---
