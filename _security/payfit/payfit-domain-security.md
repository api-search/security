---
api_specs:
- filename: payfit-absences-api-openapi.yml
  format: yaml
  label: PayFit Absences API
  slug: payfit-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfit/openapi/payfit-absences-api-openapi.yml
- filename: payfit-collaborators-api-openapi.yml
  format: yaml
  label: PayFit Collaborators API
  slug: payfit-collaborators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfit/openapi/payfit-collaborators-api-openapi.yml
- filename: payfit-company-api-openapi.yml
  format: yaml
  label: PayFit Company API
  slug: payfit-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfit/openapi/payfit-company-api-openapi.yml
- filename: payfit-contracts-api-openapi.yml
  format: yaml
  label: PayFit Contracts API
  slug: payfit-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfit/openapi/payfit-contracts-api-openapi.yml
- filename: payfit-documents-api-openapi.yml
  format: yaml
  label: PayFit Documents API
  slug: payfit-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfit/openapi/payfit-documents-api-openapi.yml
- filename: payfit-insurance-api-openapi.yml
  format: yaml
  label: PayFit Insurance API
  slug: payfit-insurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfit/openapi/payfit-insurance-api-openapi.yml
- filename: payfit-payslips-api-openapi.yml
  format: yaml
  label: PayFit Payslips API
  slug: payfit-payslips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payfit/openapi/payfit-payslips-api-openapi.yml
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
  domain: payfit.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - facebook
  - google
  - miro
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: payfit.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May  5 23:59:59 2027 GMT
  host: payfit.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 12:25:35 2027 GMT
  host: developers.payfit.io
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
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: partner-api.payfit.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PayFit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayFit, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PayFit
provider_slug: payfit
slug: payfit-domain-security
source_filename: payfit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: payfit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  5 23:59:59 2027 GMT\n  hsts: false\n- host: developers.payfit.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 12:25:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: partner-api.payfit.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: payfit.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: payfit.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/payfit/security/payfit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payroll
- Human Resources
- Europe Payroll
- Time and Attendance
- Employee Management
---
