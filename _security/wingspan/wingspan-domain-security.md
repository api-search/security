---
api_specs:
- filename: wingspan-1099-operations-api-openapi.yml
  format: yaml
  label: Wingspan 1099 Operations API
  slug: wingspan-1099-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-1099-operations-api-openapi.yml
- filename: wingspan-banking-management-api-openapi.yml
  format: yaml
  label: Wingspan Banking Management API
  slug: wingspan-banking-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-banking-management-api-openapi.yml
- filename: wingspan-bulk-operations-api-openapi.yml
  format: yaml
  label: Wingspan Bulk Operations API
  slug: wingspan-bulk-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-bulk-operations-api-openapi.yml
- filename: wingspan-client-management-api-openapi.yml
  format: yaml
  label: Wingspan Client Management API
  slug: wingspan-client-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-client-management-api-openapi.yml
- filename: wingspan-collaborator-management-api-openapi.yml
  format: yaml
  label: Wingspan Collaborator Management API
  slug: wingspan-collaborator-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-collaborator-management-api-openapi.yml
- filename: wingspan-custom-field-management-api-openapi.yml
  format: yaml
  label: Wingspan Custom Field Management API
  slug: wingspan-custom-field-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-custom-field-management-api-openapi.yml
- filename: wingspan-deprecated-api-openapi.yml
  format: yaml
  label: Wingspan Deprecated API
  slug: wingspan-deprecated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-deprecated-api-openapi.yml
- filename: wingspan-document-signing-and-eligibility-api-openapi.yml
  format: yaml
  label: Wingspan Document Signing and Eligibility API
  slug: wingspan-document-signing-and-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-document-signing-and-eligibility-api-openapi.yml
- filename: wingspan-invoice-management-api-openapi.yml
  format: yaml
  label: Wingspan Invoice Management API
  slug: wingspan-invoice-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-invoice-management-api-openapi.yml
- filename: wingspan-merchant-category-codes-api-openapi.yml
  format: yaml
  label: Wingspan Merchant Category Codes API
  slug: wingspan-merchant-category-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-merchant-category-codes-api-openapi.yml
- filename: wingspan-payables-management-api-openapi.yml
  format: yaml
  label: Wingspan Payables Management API
  slug: wingspan-payables-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-payables-management-api-openapi.yml
- filename: wingspan-payroll-settings-api-openapi.yml
  format: yaml
  label: Wingspan Payroll Settings API
  slug: wingspan-payroll-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-payroll-settings-api-openapi.yml
- filename: wingspan-reporting-and-analytics-api-openapi.yml
  format: yaml
  label: Wingspan Reporting and Analytics API
  slug: wingspan-reporting-and-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-reporting-and-analytics-api-openapi.yml
- filename: wingspan-service-settings-api-openapi.yml
  format: yaml
  label: Wingspan Service Settings API
  slug: wingspan-service-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-service-settings-api-openapi.yml
- filename: wingspan-wingspan-wallet-api-openapi.yml
  format: yaml
  label: Wingspan Wallet API
  slug: wingspan-wingspan-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wingspan/openapi/wingspan-wingspan-wallet-api-openapi.yml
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
  domain: wingspan.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - facebook
  - google
  - microsoft
  - notion
  - stripe
hosts:
- cert_expires: Mar  2 21:10:53 2027 GMT
  host: www.wingspan.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 11:39:45 2027 GMT
  host: docs.wingspan.app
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
- cert_expires: Jan 23 23:01:44 2027 GMT
  host: api.wingspan.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Wingspan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wingspan, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Wingspan
provider_slug: wingspan
slug: wingspan-domain-security
source_filename: wingspan-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.wingspan.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 21:10:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.wingspan.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 11:39:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.wingspan.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 23:01:44 2027 GMT\n  hsts: null\ndomains:\n- domain: wingspan.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - facebook\n  - google\n  - microsoft\n  - notion\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wingspan/security/wingspan-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Payroll
- Contractors
- Invoicing
- Tax
- Fintech
- Freelance Economy
---
