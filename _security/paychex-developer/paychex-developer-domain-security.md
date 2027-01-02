---
api_specs:
- filename: paychex-developer-companies-api-openapi.yml
  format: yaml
  label: Paychex Companies API
  slug: paychex-developer-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-companies-api-openapi.yml
- filename: paychex-developer-time-entries-api-openapi.yml
  format: yaml
  label: Paychex Time Entries API
  slug: paychex-developer-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-time-entries-api-openapi.yml
- filename: paychex-developer-workers-api-openapi.yml
  format: yaml
  label: Paychex Workers API
  slug: paychex-developer-workers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-workers-api-openapi.yml
- filename: paychex-developer-authentication-api-openapi.yml
  format: yaml
  label: Paychex Authentication API
  slug: paychex-developer-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-authentication-api-openapi.yml
- filename: paychex-developer-company-api-openapi.yml
  format: yaml
  label: Paychex Company API
  slug: paychex-developer-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-company-api-openapi.yml
- filename: paychex-developer-management-api-openapi.yml
  format: yaml
  label: Paychex Management API
  slug: paychex-developer-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-management-api-openapi.yml
- filename: paychex-developer-payroll-api-openapi.yml
  format: yaml
  label: Paychex Payroll API
  slug: paychex-developer-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-payroll-api-openapi.yml
- filename: paychex-developer-webhooks-api-openapi.yml
  format: yaml
  label: Paychex Webhooks API
  slug: paychex-developer-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-webhooks-api-openapi.yml
- filename: paychex-developer-worker-api-openapi.yml
  format: yaml
  label: Paychex Worker API
  slug: paychex-developer-worker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paychex-developer/openapi/paychex-developer-worker-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paychex.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - openai
  - webex
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: www.paychex.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 16 04:58:50 2027 GMT
  host: developer.paychex.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: api.paychex.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Paychex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paychex, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Paychex
provider_slug: paychex-developer
slug: paychex-developer-domain-security
source_filename: paychex-developer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paychex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.paychex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 04:58:50 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: api.paychex.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: paychex.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paychex-developer/security/paychex-developer-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Benefits
- HCM
- Human Resources
- Paychex Flex
- Payroll
- Time and Attendance
- Workforce
- Fortune 1000
- Employee Benefits
---
