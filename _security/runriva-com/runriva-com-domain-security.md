---
api_specs:
- filename: runriva-com-account-api-openapi.yml
  format: yaml
  label: RunRiva Account API
  slug: runriva-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runriva-com/openapi/runriva-com-account-api-openapi.yml
- filename: runriva-com-discovery-api-openapi.yml
  format: yaml
  label: RunRiva Discovery API
  slug: runriva-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runriva-com/openapi/runriva-com-discovery-api-openapi.yml
- filename: runriva-com-questions-api-openapi.yml
  format: yaml
  label: RunRiva Questions API
  slug: runriva-com-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runriva-com/openapi/runriva-com-questions-api-openapi.yml
- filename: runriva-com-reports-api-openapi.yml
  format: yaml
  label: RunRiva Reports API
  slug: runriva-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runriva-com/openapi/runriva-com-reports-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: runriva.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 20:59:17 2027 GMT
  host: runriva.com
  hsts: false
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
- cert_expires: Feb 12 23:10:54 2027 GMT
  host: quizbase.runriva.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RunRiva Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RunRiva, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: RunRiva
provider_slug: runriva-com
slug: runriva-com-domain-security
source_filename: runriva-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runriva.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:59:17 2027 GMT\n  hsts: false\n- host: quizbase.runriva.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 23:10:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: runriva.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runriva-com/security/runriva-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Quiz
- Trivia
- Education
- Entertainment
---
