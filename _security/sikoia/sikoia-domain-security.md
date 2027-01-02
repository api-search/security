---
api_specs:
- filename: sikoia-adverse-media-api-openapi.yml
  format: yaml
  label: Sikoia Adverse Media API
  slug: sikoia-adverse-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-adverse-media-api-openapi.yml
- filename: sikoia-affordability-insights-api-openapi.yml
  format: yaml
  label: Sikoia Affordability Insights API
  slug: sikoia-affordability-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-affordability-insights-api-openapi.yml
- filename: sikoia-authentication-api-openapi.yml
  format: yaml
  label: Sikoia Authentication API
  slug: sikoia-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-authentication-api-openapi.yml
- filename: sikoia-banking-api-openapi.yml
  format: yaml
  label: Sikoia Banking API
  slug: sikoia-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-banking-api-openapi.yml
- filename: sikoia-cases-api-openapi.yml
  format: yaml
  label: Sikoia Cases API
  slug: sikoia-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-cases-api-openapi.yml
- filename: sikoia-checklist-api-openapi.yml
  format: yaml
  label: Sikoia Checklist API
  slug: sikoia-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-checklist-api-openapi.yml
- filename: sikoia-companies-people-api-openapi.yml
  format: yaml
  label: Sikoia Companies & People API
  slug: sikoia-companies-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-companies-people-api-openapi.yml
- filename: sikoia-company-credit-report-api-openapi.yml
  format: yaml
  label: Sikoia Company Credit Report API
  slug: sikoia-company-credit-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-company-credit-report-api-openapi.yml
- filename: sikoia-company-registry-api-openapi.yml
  format: yaml
  label: Sikoia Company Registry API
  slug: sikoia-company-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-company-registry-api-openapi.yml
- filename: sikoia-data-sources-api-openapi.yml
  format: yaml
  label: Sikoia Data Sources API
  slug: sikoia-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-data-sources-api-openapi.yml
- filename: sikoia-documents-api-openapi.yml
  format: yaml
  label: Sikoia Documents API
  slug: sikoia-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-documents-api-openapi.yml
- filename: sikoia-excel-report-api-openapi.yml
  format: yaml
  label: Sikoia Excel Report API
  slug: sikoia-excel-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-excel-report-api-openapi.yml
- filename: sikoia-identity-verification-api-openapi.yml
  format: yaml
  label: Sikoia Identity Verification API
  slug: sikoia-identity-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-identity-verification-api-openapi.yml
- filename: sikoia-income-employer-verification-api-openapi.yml
  format: yaml
  label: Sikoia Income & Employer Verification API
  slug: sikoia-income-employer-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-income-employer-verification-api-openapi.yml
- filename: sikoia-online-data-api-openapi.yml
  format: yaml
  label: Sikoia Online Data API
  slug: sikoia-online-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-online-data-api-openapi.yml
- filename: sikoia-peps-sanctions-api-openapi.yml
  format: yaml
  label: Sikoia PEPs & Sanctions API
  slug: sikoia-peps-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-peps-sanctions-api-openapi.yml
- filename: sikoia-user-management-api-openapi.yml
  format: yaml
  label: Sikoia User Management API
  slug: sikoia-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-user-management-api-openapi.yml
- filename: sikoia-validation-checklists-api-openapi.yml
  format: yaml
  label: Sikoia Validation Checklists API
  slug: sikoia-validation-checklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-validation-checklists-api-openapi.yml
- filename: sikoia-webhooks-api-openapi.yml
  format: yaml
  label: Sikoia Webhooks API
  slug: sikoia-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sikoia/openapi/sikoia-webhooks-api-openapi.yml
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
  domain: sikoia.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  9 09:04:03 2027 GMT
  host: sikoia.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 02:48:54 2027 GMT
  host: docs.sikoia.com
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
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: api.sikoia.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sikoia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sikoia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Sikoia
provider_slug: sikoia
slug: sikoia-domain-security
source_filename: sikoia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sikoia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 09:04:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.sikoia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 02:48:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.sikoia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sikoia.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sikoia/security/sikoia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Services
- Identity Verification
- KYC
- KYB
- Onboarding
- Open Banking
- Credit
- Affordability
- Fraud & AML
- Document Verification
- RegTech
---
