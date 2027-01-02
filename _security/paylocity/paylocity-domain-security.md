---
api_specs:
- filename: paylocity-background-check-api-openapi.yml
  format: yaml
  label: Paylocity Background Check API
  slug: paylocity-background-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylocity/openapi/paylocity-background-check-api-openapi.yml
- filename: paylocity-company-api-openapi.yml
  format: yaml
  label: Paylocity Company API
  slug: paylocity-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylocity/openapi/paylocity-company-api-openapi.yml
- filename: paylocity-deductions-api-openapi.yml
  format: yaml
  label: Paylocity Deductions API
  slug: paylocity-deductions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylocity/openapi/paylocity-deductions-api-openapi.yml
- filename: paylocity-earnings-api-openapi.yml
  format: yaml
  label: Paylocity Earnings API
  slug: paylocity-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylocity/openapi/paylocity-earnings-api-openapi.yml
- filename: paylocity-employees-api-openapi.yml
  format: yaml
  label: Paylocity Employees API
  slug: paylocity-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylocity/openapi/paylocity-employees-api-openapi.yml
- filename: paylocity-lms-api-openapi.yml
  format: yaml
  label: Paylocity LMS API
  slug: paylocity-lms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylocity/openapi/paylocity-lms-api-openapi.yml
- filename: paylocity-payroll-api-openapi.yml
  format: yaml
  label: Paylocity Payroll API
  slug: paylocity-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylocity/openapi/paylocity-payroll-api-openapi.yml
- filename: paylocity-scheduling-api-openapi.yml
  format: yaml
  label: Paylocity Scheduling API
  slug: paylocity-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylocity/openapi/paylocity-scheduling-api-openapi.yml
- filename: paylocity-taxes-api-openapi.yml
  format: yaml
  label: Paylocity Taxes API
  slug: paylocity-taxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylocity/openapi/paylocity-taxes-api-openapi.yml
- filename: paylocity-time-api-openapi.yml
  format: yaml
  label: Paylocity Time API
  slug: paylocity-time-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paylocity/openapi/paylocity-time-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: paylocity.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - hubspot
  - postman
  - twilio
hosts:
- cert_expires: Feb  5 01:28:35 2027 GMT
  host: www.paylocity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 09:06:54 2027 GMT
  host: developer.paylocity.com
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
- cert_expires: Jan  2 23:59:59 2027 GMT
  host: api.paylocity.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Paylocity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paylocity, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Paylocity
provider_slug: paylocity
slug: paylocity-domain-security
source_filename: paylocity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.paylocity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 01:28:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.paylocity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 09:06:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.paylocity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: paylocity.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: -all\n\
  \  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - hubspot\n  - postman\n  - twilio\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/paylocity/security/paylocity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- Payroll
- HCM
- Benefits
- Workforce Management
- Time Tracking
- Employee Benefits
---
