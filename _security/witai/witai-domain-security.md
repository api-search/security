---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; account=271b0beda0771d006aa3a6c11b05187d456d6c239b46cb5241196095b09c92af"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wit.ai
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: www.wit.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 2
    target: wit-edge.fallback.c10r.facebook.com.
  tls_version: TLSv1.3
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: wit.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 2
    target: wit-edge.fallback.c10r.facebook.com.
  tls_version: TLSv1.3
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: api.wit.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 2
    target: wit-edge.fallback.c10r.facebook.com.
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wit.AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wit.AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wit.AI
provider_slug: witai
slug: witai-domain-security
source_filename: witai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wit.ai\n  https_record:\n    present: true\n    priority: 2\n    target: wit-edge.fallback.c10r.facebook.com.\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: wit.ai\n  https_record:\n    present: true\n    priority: 2\n    target: wit-edge.fallback.c10r.facebook.com.\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wit.ai\n  https_record:\n    present: true\n    priority: 2\n    target: wit-edge.fallback.c10r.facebook.com.\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: null\ndomains:\n- domain: wit.ai\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa:\n  - 0 issue \"digicert.com; account=271b0beda0771d006aa3a6c11b05187d456d6c239b46cb5241196095b09c92af\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/witai/security/witai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Natural Language Processing
- Speech Recognition
- Speech-to-Text
- Text-to-Speech
- Intents
- Entities
- Voice
- Conversational AI
- Machine Learning
- Meta
---
