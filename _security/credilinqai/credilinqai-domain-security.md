---
api_specs:
- filename: credilinqai-authentication-api-openapi.yml
  format: yaml
  label: Credilinq.ai Authentication API
  slug: credilinqai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credilinqai/openapi/credilinqai-authentication-api-openapi.yml
- filename: credilinqai-customers-api-openapi.yml
  format: yaml
  label: Credilinq.ai Customers API
  slug: credilinqai-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credilinqai/openapi/credilinqai-customers-api-openapi.yml
- filename: credilinqai-kyc-api-openapi.yml
  format: yaml
  label: Credilinq.ai KYC API
  slug: credilinqai-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credilinqai/openapi/credilinqai-kyc-api-openapi.yml
- filename: credilinqai-loans-api-openapi.yml
  format: yaml
  label: Credilinq.ai Loans API
  slug: credilinqai-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credilinqai/openapi/credilinqai-loans-api-openapi.yml
- filename: credilinqai-miscellaneous-api-openapi.yml
  format: yaml
  label: Credilinq.ai Miscellaneous API
  slug: credilinqai-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credilinqai/openapi/credilinqai-miscellaneous-api-openapi.yml
- filename: credilinqai-onboarding-api-openapi.yml
  format: yaml
  label: Credilinq.ai Onboarding API
  slug: credilinqai-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credilinqai/openapi/credilinqai-onboarding-api-openapi.yml
- filename: credilinqai-payment-api-openapi.yml
  format: yaml
  label: Credilinq.ai Payment API
  slug: credilinqai-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credilinqai/openapi/credilinqai-payment-api-openapi.yml
- filename: credilinqai-report-api-openapi.yml
  format: yaml
  label: Credilinq.ai Report API
  slug: credilinqai-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/credilinqai/openapi/credilinqai-report-api-openapi.yml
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
  domain: credilinq.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 12 09:07:51 2027 GMT
  host: credilinq.ai
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 14:45:52 2027 GMT
  host: docs.credilinq.ai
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
- cert_expires: May 12 00:05:46 2027 GMT
  host: api.credilinq.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Credilinq.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Credilinq.ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Credilinq.ai
provider_slug: credilinqai
slug: credilinqai-domain-security
source_filename: credilinqai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: credilinq.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 09:07:51 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: docs.credilinq.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 14:45:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.credilinq.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 12 00:05:46 2027 GMT\n  hsts: false\ndomains:\n- domain: credilinq.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/credilinqai/security/credilinqai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Embedded Finance
- Lending
- Buy Now Pay Later
- Credit
- Payments
- KYC
- B2B
---
