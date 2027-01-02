---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com; account=271b0beda0771d006aa3a6c11b05187d456d6c239b46cb5241196095b09c92af"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: meta.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - zoom
- bimi: false
  caa:
  - 0 issue "digicert.com; account=271b0beda0771d006aa3a6c11b05187d456d6c239b46cb5241196095b09c92af"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: meta.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - hubspot
  - microsoft
  - openai
  - slack
  - stripe
  - zoom
hosts:
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: dev.meta.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: llama.developer.meta.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 2
    target: star.fallback.c10r.facebook.com.
  tls_version: TLSv1.3
- cert_expires: Dec 24 23:59:59 2026 GMT
  host: api.llama.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 2
    target: star.fallback.c10r.facebook.com.
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Llama Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Llama, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Llama
provider_slug: llama
slug: llama-domain-security
source_filename: llama-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dev.meta.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: llama.developer.meta.com\n  https_record:\n    present: true\n    priority: 2\n    target: star.fallback.c10r.facebook.com.\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.llama.com\n  https_record:\n    present: true\n    priority: 2\n    target: star.fallback.c10r.facebook.com.\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 24 23:59:59 2026 GMT\n  hsts: null\ndomains:\n- domain: meta.ai\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa:\n  - 0 issue \"digicert.com; account=271b0beda0771d006aa3a6c11b05187d456d6c239b46cb5241196095b09c92af\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - zoom\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: meta.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com; account=271b0beda0771d006aa3a6c11b05187d456d6c239b46cb5241196095b09c92af\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  - zoom\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/llama/security/llama-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LLM
- Machine Learning
- Meta
- Open Source
- Natural Language Processing
- Foundation Models
---
