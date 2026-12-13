---
api_specs:
- filename: keka-assets-api-openapi.yml
  format: yaml
  label: Keka HR Assets API
  slug: keka-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-assets-api-openapi.yml
- filename: keka-attendance-api-openapi.yml
  format: yaml
  label: Keka HR Attendance API
  slug: keka-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-attendance-api-openapi.yml
- filename: keka-authentication-api-openapi.yml
  format: yaml
  label: Keka HR Authentication API
  slug: keka-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-authentication-api-openapi.yml
- filename: keka-bgv-apis-api-openapi.yml
  format: yaml
  label: Keka HR BGV APIs API
  slug: keka-bgv-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-bgv-apis-api-openapi.yml
- filename: keka-core-hr-api-openapi.yml
  format: yaml
  label: Keka HR Core HR API
  slug: keka-core-hr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-core-hr-api-openapi.yml
- filename: keka-documents-api-openapi.yml
  format: yaml
  label: Keka HR Documents API
  slug: keka-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-documents-api-openapi.yml
- filename: keka-expense-api-openapi.yml
  format: yaml
  label: Keka HR Expense API
  slug: keka-expense-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-expense-api-openapi.yml
- filename: keka-hire-api-openapi.yml
  format: yaml
  label: Keka HR Hire API
  slug: keka-hire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-hire-api-openapi.yml
- filename: keka-leave-api-openapi.yml
  format: yaml
  label: Keka HR Leave API
  slug: keka-leave-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-leave-api-openapi.yml
- filename: keka-payroll-api-openapi.yml
  format: yaml
  label: Keka HR Payroll API
  slug: keka-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-payroll-api-openapi.yml
- filename: keka-pms-api-openapi.yml
  format: yaml
  label: Keka HR PMS API
  slug: keka-pms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-pms-api-openapi.yml
- filename: keka-psa-api-openapi.yml
  format: yaml
  label: Keka HR PSA API
  slug: keka-psa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-psa-api-openapi.yml
- filename: keka-requisitions-api-openapi.yml
  format: yaml
  label: Keka HR Requisitions API
  slug: keka-requisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-requisitions-api-openapi.yml
- filename: keka-skills-api-openapi.yml
  format: yaml
  label: Keka HR Skills API
  slug: keka-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keka/openapi/keka-skills-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issuewild "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: keka.com
  spf: true
hosts:
- cert_expires: Apr  4 23:59:59 2027 GMT
  host: www.keka.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 28 20:46:47 2027 GMT
  host: developers.keka.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Keka HR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Keka HR, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Keka HR
provider_slug: keka
slug: keka-domain-security
source_filename: keka-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.keka.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.keka.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 20:46:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: keka.com\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keka/security/keka-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- Payroll
- Attendance
- Leave Management
- Performance Management
- Employee Management
- India
- HRMS
---
