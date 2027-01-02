---
api_specs:
- filename: hyperverge-database-verification-api-openapi.yml
  format: yaml
  label: HyperVerge Database Verification API
  slug: hyperverge-database-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperverge/openapi/hyperverge-database-verification-api-openapi.yml
- filename: hyperverge-face-match-api-openapi.yml
  format: yaml
  label: HyperVerge Face Match API
  slug: hyperverge-face-match-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperverge/openapi/hyperverge-face-match-api-openapi.yml
- filename: hyperverge-input-validation-api-openapi.yml
  format: yaml
  label: HyperVerge Input Validation API
  slug: hyperverge-input-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperverge/openapi/hyperverge-input-validation-api-openapi.yml
- filename: hyperverge-kyc-ocr-api-openapi.yml
  format: yaml
  label: HyperVerge KYC OCR API
  slug: hyperverge-kyc-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperverge/openapi/hyperverge-kyc-ocr-api-openapi.yml
- filename: hyperverge-matching-api-openapi.yml
  format: yaml
  label: HyperVerge Matching API
  slug: hyperverge-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hyperverge/openapi/hyperverge-matching-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hyperverge.co
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 27 00:32:50 2027 GMT
  host: hyperverge.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  3 03:46:05 2027 GMT
  host: ind-faceid.hyperverge.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 27 23:59:59 2027 GMT
  host: documentation.hyperverge.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HyperVerge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HyperVerge, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: HyperVerge
provider_slug: hyperverge
slug: hyperverge-domain-security
source_filename: hyperverge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hyperverge.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 00:32:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ind-faceid.hyperverge.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  3 03:46:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: documentation.hyperverge.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: hyperverge.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hyperverge/security/hyperverge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Identity Verification
- KYC
- Face Authentication
- Liveness
- Document Verification
- India
- AML
- Onboarding
- Fraud Prevention
- Artificial Intelligence
---
