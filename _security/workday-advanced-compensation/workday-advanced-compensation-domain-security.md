---
api_specs:
- filename: workday-advanced-compensation-bonus-plans-api-openapi.yml
  format: yaml
  label: Workday Advanced Compensation Bonus Plans API
  slug: workday-advanced-compensation-bonus-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-advanced-compensation/openapi/_ae-authored/workday-advanced-compensation-bonus-plans-api-openapi.yml
- filename: workday-advanced-compensation-compensation-budgets-api-openapi.yml
  format: yaml
  label: Workday Advanced Compensation Budgets API
  slug: workday-advanced-compensation-compensation-budgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-advanced-compensation/openapi/_ae-authored/workday-advanced-compensation-compensation-budgets-api-openapi.yml
- filename: workday-advanced-compensation-compensation-grades-api-openapi.yml
  format: yaml
  label: Workday Advanced Compensation Grades API
  slug: workday-advanced-compensation-compensation-grades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-advanced-compensation/openapi/_ae-authored/workday-advanced-compensation-compensation-grades-api-openapi.yml
- filename: workday-advanced-compensation-compensation-plans-api-openapi.yml
  format: yaml
  label: Workday Advanced Compensation Plans API
  slug: workday-advanced-compensation-compensation-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-advanced-compensation/openapi/_ae-authored/workday-advanced-compensation-compensation-plans-api-openapi.yml
- filename: workday-advanced-compensation-compensation-reviews-api-openapi.yml
  format: yaml
  label: Workday Advanced Compensation Reviews API
  slug: workday-advanced-compensation-compensation-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-advanced-compensation/openapi/_ae-authored/workday-advanced-compensation-compensation-reviews-api-openapi.yml
- filename: workday-advanced-compensation-employee-compensation-api-openapi.yml
  format: yaml
  label: Workday Advanced Compensation Employee Compensation API
  slug: workday-advanced-compensation-employee-compensation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-advanced-compensation/openapi/_ae-authored/workday-advanced-compensation-employee-compensation-api-openapi.yml
- filename: workday-advanced-compensation-merit-plans-api-openapi.yml
  format: yaml
  label: Workday Advanced Compensation Merit Plans API
  slug: workday-advanced-compensation-merit-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-advanced-compensation/openapi/_ae-authored/workday-advanced-compensation-merit-plans-api-openapi.yml
- filename: workday-advanced-compensation-stock-plans-api-openapi.yml
  format: yaml
  label: Workday Advanced Compensation Stock Plans API
  slug: workday-advanced-compensation-stock-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-advanced-compensation/openapi/_ae-authored/workday-advanced-compensation-stock-plans-api-openapi.yml
- filename: workday-advanced-compensation-prompt-values-api-openapi.yml
  format: yaml
  label: Workday Advanced Compensation Prompt Values API
  slug: workday-advanced-compensation-prompt-values-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-advanced-compensation/openapi/workday-advanced-compensation-prompt-values-api-openapi.yml
- filename: workday-advanced-compensation-scorecardresults-api-openapi.yml
  format: yaml
  label: Workday Advanced Compensation Scorecard Results API
  slug: workday-advanced-compensation-scorecardresults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-advanced-compensation/openapi/workday-advanced-compensation-scorecardresults-api-openapi.yml
- filename: workday-advanced-compensation-scorecards-api-openapi.yml
  format: yaml
  label: Workday Advanced Compensation Scorecards API
  slug: workday-advanced-compensation-scorecards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-advanced-compensation/openapi/workday-advanced-compensation-scorecards-api-openapi.yml
- filename: workday-advanced-compensation-workers-api-openapi.yml
  format: yaml
  label: Workday Advanced Compensation Workers API
  slug: workday-advanced-compensation-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-advanced-compensation/openapi/workday-advanced-compensation-workers-api-openapi.yml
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
  domain: workday.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
  - stripe
  - twilio
  - webex
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.workday.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 29 00:09:34 2027 GMT
  host: community.workday.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 04:12:15 2027 GMT
  host: api.workday.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Workday Advanced Compensation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workday Advanced Compensation, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Workday Advanced Compensation
provider_slug: workday-advanced-compensation
slug: workday-advanced-compensation-domain-security
source_filename: workday-advanced-compensation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.workday.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: community.workday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:09:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: api.workday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 04:12:15 2027 GMT\n  hsts: null\ndomains:\n- domain: workday.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n\
  \  - slack\n  - stripe\n  - twilio\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workday-advanced-compensation/security/workday-advanced-compensation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Compensation
- Human Resources
- Payroll
- HCM
- Enterprise Software
- Total Rewards
- Bonus
- Merit
- Stock-Compensation
- SOAP
- Software-as-a-Service
---
