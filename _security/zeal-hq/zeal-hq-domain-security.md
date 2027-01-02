---
api_specs:
- filename: zeal-hq-companies-api-openapi.yml
  format: yaml
  label: Zeal Companies API
  slug: zeal-hq-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeal-hq/openapi/zeal-hq-companies-api-openapi.yml
- filename: zeal-hq-contractor-payments-api-openapi.yml
  format: yaml
  label: Zeal Contractor Payments API
  slug: zeal-hq-contractor-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeal-hq/openapi/zeal-hq-contractor-payments-api-openapi.yml
- filename: zeal-hq-contractors-api-openapi.yml
  format: yaml
  label: Zeal Contractors API
  slug: zeal-hq-contractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeal-hq/openapi/zeal-hq-contractors-api-openapi.yml
- filename: zeal-hq-employee-check-api-openapi.yml
  format: yaml
  label: Zeal Employee Check API
  slug: zeal-hq-employee-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeal-hq/openapi/zeal-hq-employee-check-api-openapi.yml
- filename: zeal-hq-employees-api-openapi.yml
  format: yaml
  label: Zeal Employees API
  slug: zeal-hq-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeal-hq/openapi/zeal-hq-employees-api-openapi.yml
- filename: zeal-hq-funding-api-openapi.yml
  format: yaml
  label: Zeal Funding API
  slug: zeal-hq-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeal-hq/openapi/zeal-hq-funding-api-openapi.yml
- filename: zeal-hq-onboarding-api-openapi.yml
  format: yaml
  label: Zeal Onboarding API
  slug: zeal-hq-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeal-hq/openapi/zeal-hq-onboarding-api-openapi.yml
- filename: zeal-hq-pay-schedules-api-openapi.yml
  format: yaml
  label: Zeal Pay Schedules API
  slug: zeal-hq-pay-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeal-hq/openapi/zeal-hq-pay-schedules-api-openapi.yml
- filename: zeal-hq-reports-api-openapi.yml
  format: yaml
  label: Zeal Reports API
  slug: zeal-hq-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeal-hq/openapi/zeal-hq-reports-api-openapi.yml
- filename: zeal-hq-tax-api-openapi.yml
  format: yaml
  label: Zeal Tax API
  slug: zeal-hq-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zeal-hq/openapi/zeal-hq-tax-api-openapi.yml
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
  domain: zeal.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Jan 18 19:27:58 2027 GMT
  host: www.zeal.com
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
- cert_expires: Feb 28 07:29:56 2027 GMT
  host: docs.zeal.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: api.zeal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Zeal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zeal, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zeal
provider_slug: zeal-hq
slug: zeal-hq-domain-security
source_filename: zeal-hq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zeal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 19:27:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.zeal.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 07:29:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.zeal.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zeal.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zeal-hq/security/zeal-hq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payroll
- Embedded Finance
- Fintech
- Tax Compliance
- Contractors
- Human Resources
---
