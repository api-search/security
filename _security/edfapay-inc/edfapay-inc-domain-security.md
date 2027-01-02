---
api_specs:
- filename: edfapay-inc-branch-management-api-openapi.yml
  format: yaml
  label: EdfaPay, Inc. Branch Management API
  slug: edfapay-inc-branch-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edfapay-inc/openapi/edfapay-inc-branch-management-api-openapi.yml
- filename: edfapay-inc-merchant-management-api-openapi.yml
  format: yaml
  label: EdfaPay, Inc. Merchant Management API
  slug: edfapay-inc-merchant-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edfapay-inc/openapi/edfapay-inc-merchant-management-api-openapi.yml
- filename: edfapay-inc-partner-management-api-openapi.yml
  format: yaml
  label: EdfaPay, Inc. Partner Management API
  slug: edfapay-inc-partner-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edfapay-inc/openapi/edfapay-inc-partner-management-api-openapi.yml
- filename: edfapay-inc-payment-api-openapi.yml
  format: yaml
  label: EdfaPay, Inc. Payment API
  slug: edfapay-inc-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edfapay-inc/openapi/edfapay-inc-payment-api-openapi.yml
- filename: edfapay-inc-role-management-api-openapi.yml
  format: yaml
  label: EdfaPay, Inc. Role Management API
  slug: edfapay-inc-role-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edfapay-inc/openapi/edfapay-inc-role-management-api-openapi.yml
- filename: edfapay-inc-transaction-management-api-openapi.yml
  format: yaml
  label: EdfaPay, Inc. Transaction Management API
  slug: edfapay-inc-transaction-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edfapay-inc/openapi/edfapay-inc-transaction-management-api-openapi.yml
- filename: edfapay-inc-user-management-api-openapi.yml
  format: yaml
  label: EdfaPay, Inc. User Management API
  slug: edfapay-inc-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/edfapay-inc/openapi/edfapay-inc-user-management-api-openapi.yml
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
  domain: edfapay.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 01:39:55 2027 GMT
  host: edfapay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 13:21:32 2027 GMT
  host: docs.edfapay.com
  hsts: null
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
- cert_expires: Apr 17 08:44:16 2027 GMT
  host: revamp-api.edfapay.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EdfaPay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EdfaPay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: EdfaPay
provider_slug: edfapay-inc
slug: edfapay-inc-domain-security
source_filename: edfapay-inc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: edfapay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 01:39:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.edfapay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 13:21:32 2027 GMT\n  hsts: null\n- host: revamp-api.edfapay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 17 08:44:16 2027 GMT\n  hsts: null\ndomains:\n- domain: edfapay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/edfapay-inc/security/edfapay-inc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Payments
- Payment Gateway
- Fintech
- SoftPOS
- Apple Pay
- Saudi Arabia
- Merchant Onboarding
- MENA
---
