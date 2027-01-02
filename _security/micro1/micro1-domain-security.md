---
api_specs:
- filename: micro1-interview-api-openapi.yml
  format: yaml
  label: micro1 Interview API
  slug: micro1-interview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micro1/openapi/micro1-interview-api-openapi.yml
- filename: micro1-interview-reports-api-openapi.yml
  format: yaml
  label: micro1 Interview Reports API
  slug: micro1-interview-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micro1/openapi/micro1-interview-reports-api-openapi.yml
- filename: micro1-invite-candidate-api-openapi.yml
  format: yaml
  label: micro1 Invite Candidate API
  slug: micro1-invite-candidate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micro1/openapi/micro1-invite-candidate-api-openapi.yml
- filename: micro1-job-api-openapi.yml
  format: yaml
  label: micro1 Job API
  slug: micro1-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micro1/openapi/micro1-job-api-openapi.yml
- filename: micro1-job-applicant-api-openapi.yml
  format: yaml
  label: micro1 Job Applicant API
  slug: micro1-job-applicant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micro1/openapi/micro1-job-applicant-api-openapi.yml
- filename: micro1-webhook-api-openapi.yml
  format: yaml
  label: micro1 Webhook API
  slug: micro1-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/micro1/openapi/micro1-webhook-api-openapi.yml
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
  domain: micro1.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Jan 26 17:13:59 2027 GMT
  host: www.micro1.ai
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
- cert_expires: Jan 29 22:17:02 2027 GMT
  host: ai-recruiter.micro1.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 23:59:59 2027 GMT
  host: public.api.micro1.ai
  hsts: null
  https: true
  https_record:
    alpn:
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
name: micro1 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for micro1, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: micro1
provider_slug: micro1
slug: micro1-domain-security
source_filename: micro1-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.micro1.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 17:13:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ai-recruiter.micro1.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 22:17:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: public.api.micro1.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: micro1.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  -\
  \ microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/micro1/security/micro1-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Recruiting
- Hiring
- AI Interviews
- Talent Assessment
- Candidate Screening
- Applicant Tracking
- Human Resources
- Proctoring
- Webhook
- Agent-Native
- AI Training Data
- A2A
---
