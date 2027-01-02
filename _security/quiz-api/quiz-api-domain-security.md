---
api_specs:
- filename: quiz-api-discovery-api-openapi.yml
  format: yaml
  label: QuizAPI Discovery API
  slug: quiz-api-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-api/openapi/quiz-api-discovery-api-openapi.yml
- filename: quiz-api-questions-api-openapi.yml
  format: yaml
  label: QuizAPI Questions API
  slug: quiz-api-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-api/openapi/quiz-api-questions-api-openapi.yml
- filename: quiz-api-quizzes-api-openapi.yml
  format: yaml
  label: QuizAPI Quizzes API
  slug: quiz-api-quizzes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiz-api/openapi/quiz-api-quizzes-api-openapi.yml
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
  domain: quizapi.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 08:10:02 2027 GMT
  host: quizapi.io
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: QuizAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for QuizAPI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: QuizAPI
provider_slug: quiz-api
slug: quiz-api-domain-security
source_filename: quiz-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quizapi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 08:10:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: quizapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quiz-api/security/quiz-api-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Quizzes
- Trivia
- Education
- Assessment
- Content
---
