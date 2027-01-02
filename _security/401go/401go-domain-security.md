---
api_specs:
- filename: 401go-affiliates-firms-api-openapi.yml
  format: yaml
  label: 401GO Affiliates & Firms API
  slug: 401go-affiliates-firms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/401go/openapi/401go-affiliates-firms-api-openapi.yml
- filename: 401go-beneficiaries-api-openapi.yml
  format: yaml
  label: 401GO Beneficiaries API
  slug: 401go-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/401go/openapi/401go-beneficiaries-api-openapi.yml
- filename: 401go-companies-plans-api-openapi.yml
  format: yaml
  label: 401GO Companies & Plans API
  slug: 401go-companies-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/401go/openapi/401go-companies-plans-api-openapi.yml
- filename: 401go-contributions-payroll-api-openapi.yml
  format: yaml
  label: 401GO Contributions & Payroll API
  slug: 401go-contributions-payroll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/401go/openapi/401go-contributions-payroll-api-openapi.yml
- filename: 401go-documents-api-openapi.yml
  format: yaml
  label: 401GO Documents API
  slug: 401go-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/401go/openapi/401go-documents-api-openapi.yml
- filename: 401go-investments-portfolios-api-openapi.yml
  format: yaml
  label: 401GO Investments & Portfolios API
  slug: 401go-investments-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/401go/openapi/401go-investments-portfolios-api-openapi.yml
- filename: 401go-money-movement-api-openapi.yml
  format: yaml
  label: 401GO Money Movement API
  slug: 401go-money-movement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/401go/openapi/401go-money-movement-api-openapi.yml
- filename: 401go-notifications-api-openapi.yml
  format: yaml
  label: 401GO Notifications API
  slug: 401go-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/401go/openapi/401go-notifications-api-openapi.yml
- filename: 401go-participants-api-openapi.yml
  format: yaml
  label: 401GO Participants API
  slug: 401go-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/401go/openapi/401go-participants-api-openapi.yml
- filename: 401go-retirement-planning-api-openapi.yml
  format: yaml
  label: 401GO Retirement Planning API
  slug: 401go-retirement-planning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/401go/openapi/401go-retirement-planning-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: 401go.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 25 14:46:42 2027 GMT
  host: 401go.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 10:02:00 2027 GMT
  host: developer.401go.com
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
- cert_expires: Feb  4 10:39:01 2027 GMT
  host: app.401go.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 401GO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 401GO, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: 401GO
provider_slug: 401go
slug: 401go-domain-security
source_filename: 401go-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 401go.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:46:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.401go.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 10:02:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.401go.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 10:39:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: 401go.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/401go/security/401go-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Retirement
- 401k
- Financial Services
- Fintech
- Payroll
- Human Resources
- Benefits
- Investment
- Wealth Management
- Employee Benefits
---
