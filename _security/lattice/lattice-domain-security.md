---
api_specs:
- filename: lattice-competencies-api-openapi.yml
  format: yaml
  label: Lattice Competencies API
  slug: lattice-competencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lattice/openapi/lattice-competencies-api-openapi.yml
- filename: lattice-departments-api-openapi.yml
  format: yaml
  label: Lattice Departments API
  slug: lattice-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lattice/openapi/lattice-departments-api-openapi.yml
- filename: lattice-feedbacks-api-openapi.yml
  format: yaml
  label: Lattice Feedbacks API
  slug: lattice-feedbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lattice/openapi/lattice-feedbacks-api-openapi.yml
- filename: lattice-goal-updates-api-openapi.yml
  format: yaml
  label: Lattice Goal Updates API
  slug: lattice-goal-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lattice/openapi/lattice-goal-updates-api-openapi.yml
- filename: lattice-goals-api-openapi.yml
  format: yaml
  label: Lattice Goals API
  slug: lattice-goals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lattice/openapi/lattice-goals-api-openapi.yml
- filename: lattice-me-api-openapi.yml
  format: yaml
  label: Lattice Me API
  slug: lattice-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lattice/openapi/lattice-me-api-openapi.yml
- filename: lattice-review-cycles-api-openapi.yml
  format: yaml
  label: Lattice Review Cycles API
  slug: lattice-review-cycles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lattice/openapi/lattice-review-cycles-api-openapi.yml
- filename: lattice-reviewees-api-openapi.yml
  format: yaml
  label: Lattice Reviewees API
  slug: lattice-reviewees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lattice/openapi/lattice-reviewees-api-openapi.yml
- filename: lattice-reviews-api-openapi.yml
  format: yaml
  label: Lattice Reviews API
  slug: lattice-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lattice/openapi/lattice-reviews-api-openapi.yml
- filename: lattice-tags-api-openapi.yml
  format: yaml
  label: Lattice Tags API
  slug: lattice-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lattice/openapi/lattice-tags-api-openapi.yml
- filename: lattice-users-api-openapi.yml
  format: yaml
  label: Lattice Users API
  slug: lattice-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lattice/openapi/lattice-users-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lattice.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - miro
  - openai
  - stripe
  - zoom
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: latticehq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
  - zoom
hosts:
- cert_expires: Feb 27 19:44:20 2027 GMT
  host: lattice.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 05:56:43 2027 GMT
  host: developers.lattice.com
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
- cert_expires: Feb  7 05:40:50 2027 GMT
  host: api.latticehq.com
  hsts: false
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lattice Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lattice, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Lattice
provider_slug: lattice
slug: lattice-domain-security
source_filename: lattice-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lattice.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:44:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.lattice.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 05:56:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.latticehq.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 05:40:50 2027 GMT\n  hsts: false\ndomains:\n- domain: lattice.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n\
  \  - google\n  - miro\n  - openai\n  - stripe\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: latticehq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lattice/security/lattice-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- People Management
- Performance Management
- OKRs
- Goals
- Employee Engagement
- HRIS
- Compensation
- Feedback
- Surveys
---
