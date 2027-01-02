---
api_specs:
- filename: chatbreaker-getingeniousai-com-openapi.yml
  format: yaml
  label: ChatBreaker API
  slug: chatbreaker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatbreaker-getingeniousai-com/openapi/chatbreaker-getingeniousai-com-openapi.yml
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
  domain: getingeniousai.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 19 21:56:34 2027 GMT
  host: chatbreaker.getingeniousai.com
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
- cert_expires: Jan 19 21:56:34 2027 GMT
  host: admt.getingeniousai.com
  hsts: null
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
- cert_expires: Jan 19 21:56:34 2027 GMT
  host: agentblock.getingeniousai.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ChatBreaker (Ingenious AI) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChatBreaker (Ingenious AI), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ChatBreaker (Ingenious AI)
provider_slug: chatbreaker-getingeniousai-com
slug: chatbreaker-getingeniousai-com-domain-security
source_filename: chatbreaker-getingeniousai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chatbreaker.getingeniousai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 21:56:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: admt.getingeniousai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 21:56:34 2027 GMT\n  hsts: null\n- host: agentblock.getingeniousai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 21:56:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getingeniousai.com\n  dnssec: false\n  dnssec_validated: false\n \
  \ caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chatbreaker-getingeniousai-com/security/chatbreaker-getingeniousai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Red Teaming
- Chatbot Security
- Penetration Testing
- Automated Testing
- Security Score
- Canary Trap
---
