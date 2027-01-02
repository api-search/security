---
api_specs:
- filename: bamboohr-asyncapi.yml
  format: yaml
  label: BambooHR Webhooks
  slug: webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/bamboohr/refs/heads/main/openapi/bamboohr-asyncapi.yml
- filename: bamboohr-directory-api-openapi.yml
  format: yaml
  label: BambooHR Directory API
  slug: bamboohr-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bamboohr/openapi/bamboohr-directory-api-openapi.yml
- filename: bamboohr-employees-api-openapi.yml
  format: yaml
  label: BambooHR Employees API
  slug: bamboohr-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bamboohr/openapi/bamboohr-employees-api-openapi.yml
- filename: bamboohr-files-api-openapi.yml
  format: yaml
  label: BambooHR Files API
  slug: bamboohr-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bamboohr/openapi/bamboohr-files-api-openapi.yml
- filename: bamboohr-meta-api-openapi.yml
  format: yaml
  label: BambooHR Meta API
  slug: bamboohr-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bamboohr/openapi/bamboohr-meta-api-openapi.yml
- filename: bamboohr-reports-api-openapi.yml
  format: yaml
  label: BambooHR Reports API
  slug: bamboohr-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bamboohr/openapi/bamboohr-reports-api-openapi.yml
- filename: bamboohr-time-off-api-openapi.yml
  format: yaml
  label: BambooHR Time Off API
  slug: bamboohr-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bamboohr/openapi/bamboohr-time-off-api-openapi.yml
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
  domain: bamboohr.com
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
  - globalsign
  - google
  - microsoft
  - openai
  - slack
  - twilio
hosts:
- cert_expires: Mar  8 11:20:10 2027 GMT
  host: www.bamboohr.com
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
- cert_expires: Jan 29 06:07:59 2027 GMT
  host: documentation.bamboohr.com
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
- cert_expires: Mar  9 21:44:17 2027 GMT
  host: api.bamboohr.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BambooHR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BambooHR, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BambooHR
provider_slug: bamboohr
slug: bamboohr-domain-security
source_filename: bamboohr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bamboohr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 11:20:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: documentation.bamboohr.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 06:07:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bamboohr.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 21:44:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bamboohr.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n\
  \  - atlassian\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bamboohr/security/bamboohr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- HRIS
- Payroll
- Time Tracking
- Applicant Tracking
- Performance Management
---
