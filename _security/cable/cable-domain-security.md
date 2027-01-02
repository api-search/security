---
api_specs:
- filename: cable-alerts-api-openapi.yml
  format: yaml
  label: Cable Alerts API
  slug: cable-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-alerts-api-openapi.yml
- filename: cable-authentication-api-openapi.yml
  format: yaml
  label: Cable Authentication API
  slug: cable-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-authentication-api-openapi.yml
- filename: cable-business-api-openapi.yml
  format: yaml
  label: Cable Business API
  slug: cable-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-business-api-openapi.yml
- filename: cable-checks-api-openapi.yml
  format: yaml
  label: Cable Checks API
  slug: cable-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-checks-api-openapi.yml
- filename: cable-company-api-openapi.yml
  format: yaml
  label: Cable Company API
  slug: cable-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-company-api-openapi.yml
- filename: cable-customersar-api-openapi.yml
  format: yaml
  label: Cable Customer Sar API
  slug: cable-customersar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-customersar-api-openapi.yml
- filename: cable-helper-api-openapi.yml
  format: yaml
  label: Cable Helper API
  slug: cable-helper-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-helper-api-openapi.yml
- filename: cable-onboardingflow-api-openapi.yml
  format: yaml
  label: Cable Onboarding Flow API
  slug: cable-onboardingflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-onboardingflow-api-openapi.yml
- filename: cable-person-api-openapi.yml
  format: yaml
  label: Cable Person API
  slug: cable-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-person-api-openapi.yml
- filename: cable-retail-api-openapi.yml
  format: yaml
  label: Cable Retail API
  slug: cable-retail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-retail-api-openapi.yml
- filename: cable-screening-api-openapi.yml
  format: yaml
  label: Cable Screening API
  slug: cable-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-screening-api-openapi.yml
- filename: cable-suspiciousactivities-api-openapi.yml
  format: yaml
  label: Cable Suspicious Activities API
  slug: cable-suspiciousactivities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-suspiciousactivities-api-openapi.yml
- filename: cable-transactionalerts-api-openapi.yml
  format: yaml
  label: Cable Transaction Alerts API
  slug: cable-transactionalerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-transactionalerts-api-openapi.yml
- filename: cable-transactionchecks-api-openapi.yml
  format: yaml
  label: Cable Transaction Checks API
  slug: cable-transactionchecks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-transactionchecks-api-openapi.yml
- filename: cable-transactions-api-openapi.yml
  format: yaml
  label: Cable Transactions API
  slug: cable-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-transactions-api-openapi.yml
- filename: cable-transactionsuspiciousactivities-api-openapi.yml
  format: yaml
  label: Cable Transaction Suspicious Activities API
  slug: cable-transactionsuspiciousactivities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-transactionsuspiciousactivities-api-openapi.yml
- filename: cable-upload-api-openapi.yml
  format: yaml
  label: Cable Upload API
  slug: cable-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-upload-api-openapi.yml
- filename: cable-utilities-api-openapi.yml
  format: yaml
  label: Cable Utilities API
  slug: cable-utilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-utilities-api-openapi.yml
- filename: cable-identity-verification-api-openapi.yml
  format: yaml
  label: Cable Identity Verification API
  slug: cable-identity-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-identity-verification-api-openapi.yml
- filename: cable-risk-assessment-api-openapi.yml
  format: yaml
  label: Cable Risk Assessment API
  slug: cable-risk-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cable/openapi/cable-risk-assessment-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: cable.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Feb  5 17:26:46 2027 GMT
  host: cable.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 22:25:33 2027 GMT
  host: docs.cable.tech
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 14:09:53 2027 GMT
  host: transaction-api.cable.tech
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cable, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Cable
provider_slug: cable
slug: cable-domain-security
source_filename: cable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cable.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 17:26:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.cable.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 22:25:33 2027 GMT\n  hsts: null\n- host: transaction-api.cable.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 14:09:53 2027 GMT\n  hsts: null\ndomains:\n- domain: cable.tech\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cable/security/cable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Compliance
- Financial Crime
- RegTech
- AML
- Transaction Monitoring
- Screening
- Risk Assessment
- Banking
- Fintech
---
