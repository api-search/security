---
api_specs:
- filename: klaxoon-adventures-api-openapi.yml
  format: yaml
  label: Klaxoon Adventures API
  slug: klaxoon-adventures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klaxoon/openapi/klaxoon-adventures-api-openapi.yml
- filename: klaxoon-missions-api-openapi.yml
  format: yaml
  label: Klaxoon Missions API
  slug: klaxoon-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klaxoon/openapi/klaxoon-missions-api-openapi.yml
- filename: klaxoon-quizzes-api-openapi.yml
  format: yaml
  label: Klaxoon Quizzes API
  slug: klaxoon-quizzes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klaxoon/openapi/klaxoon-quizzes-api-openapi.yml
- filename: klaxoon-surveys-api-openapi.yml
  format: yaml
  label: Klaxoon Surveys API
  slug: klaxoon-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klaxoon/openapi/klaxoon-surveys-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: klaxoon.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - stripe
  - zoom
hosts:
- cert_expires: Apr  7 23:59:59 2027 GMT
  host: www.klaxoon.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 20:54:31 2027 GMT
  host: developers.klaxoon.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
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
name: Klaxoon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Klaxoon, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Klaxoon
provider_slug: klaxoon
slug: klaxoon-domain-security
source_filename: klaxoon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.klaxoon.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  7 23:59:59 2027 GMT\n  hsts: false\n- host: developers.klaxoon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 20:54:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: klaxoon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/klaxoon/security/klaxoon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Collaboration
- Meetings
- Productivity
- Team Collaboration
- Workshops
- Brainstorming
- Whiteboard
---
