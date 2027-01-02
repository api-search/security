---
api_specs:
- filename: quickchat-ai-openapi-generated.yml
  format: yaml
  label: Quickchat AI API
  slug: quickchat-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickchat-ai/openapi/_ae-authored/quickchat-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: quickchat.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: quickchat.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - hubspot
hosts:
- cert_expires: Feb  9 10:39:09 2027 GMT
  host: quickchat.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  9 10:39:09 2027 GMT
  host: app.quickchat.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Quickchat AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quickchat AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Quickchat AI
provider_slug: quickchat-ai
slug: quickchat-ai-domain-security
source_filename: quickchat-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quickchat.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 10:39:09 2027 GMT\n  hsts: false\n- host: app.quickchat.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 10:39:09 2027 GMT\n  hsts: false\ndomains:\n- domain: quickchat.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - hubspot\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: quickchat.ai\n      alpn:\n      - h2\n    agents:\
  \ []\n"
source_yaml_url: https://artifacts.apis.io/quickchat-ai/security/quickchat-ai-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Customer Service
- Sales
- E-Commerce
- Help Desk
- Company
---
