---
api_specs:
- filename: smile-identity-authentication-api-openapi.yml
  format: yaml
  label: Smile Identity Authentication API
  slug: smile-identity-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-identity/openapi/smile-identity-authentication-api-openapi.yml
- filename: smile-identity-biometric-authentication-api-openapi.yml
  format: yaml
  label: Smile Identity Biometric Authentication API
  slug: smile-identity-biometric-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-identity/openapi/smile-identity-biometric-authentication-api-openapi.yml
- filename: smile-identity-biometric-enrollment-api-openapi.yml
  format: yaml
  label: Smile Identity Biometric Enrollment API
  slug: smile-identity-biometric-enrollment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-identity/openapi/smile-identity-biometric-enrollment-api-openapi.yml
- filename: smile-identity-biometric-kyc-api-openapi.yml
  format: yaml
  label: Smile Identity Biometric KYC API
  slug: smile-identity-biometric-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-identity/openapi/smile-identity-biometric-kyc-api-openapi.yml
- filename: smile-identity-callback-replay-api-openapi.yml
  format: yaml
  label: Smile Identity Callback Replay API
  slug: smile-identity-callback-replay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-identity/openapi/smile-identity-callback-replay-api-openapi.yml
- filename: smile-identity-document-verification-api-openapi.yml
  format: yaml
  label: Smile Identity Document Verification API
  slug: smile-identity-document-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-identity/openapi/smile-identity-document-verification-api-openapi.yml
- filename: smile-identity-enhanced-document-verification-api-openapi.yml
  format: yaml
  label: Smile Identity Enhanced Document Verification API
  slug: smile-identity-enhanced-document-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-identity/openapi/smile-identity-enhanced-document-verification-api-openapi.yml
- filename: smile-identity-enhanced-kyc-api-openapi.yml
  format: yaml
  label: Smile Identity Enhanced KYC API
  slug: smile-identity-enhanced-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-identity/openapi/smile-identity-enhanced-kyc-api-openapi.yml
- filename: smile-identity-services-api-openapi.yml
  format: yaml
  label: Smile Identity Services API
  slug: smile-identity-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-identity/openapi/smile-identity-services-api-openapi.yml
- filename: smile-identity-smart-selfie-compare-api-openapi.yml
  format: yaml
  label: Smile Identity Smart Selfie Compare API
  slug: smile-identity-smart-selfie-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-identity/openapi/smile-identity-smart-selfie-compare-api-openapi.yml
- filename: smile-identity-users-api-openapi.yml
  format: yaml
  label: Smile Identity Users API
  slug: smile-identity-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-identity/openapi/smile-identity-users-api-openapi.yml
- filename: smile-identity-verification-status-api-openapi.yml
  format: yaml
  label: Smile Identity Verification Status API
  slug: smile-identity-verification-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smile-identity/openapi/smile-identity-verification-status-api-openapi.yml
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
  domain: usesmileid.com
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
  - openai
  - slack
  - twilio
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smileidentity.com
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
  - openai
  - slack
  - stripe
  - twilio
hosts:
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: usesmileid.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 07:23:45 2027 GMT
  host: docs.usesmileid.com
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
- cert_expires: Feb 13 17:49:50 2027 GMT
  host: api.smileidentity.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Smile Identity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smile Identity, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Smile Identity
provider_slug: smile-identity
slug: smile-identity-domain-security
source_filename: smile-identity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usesmileid.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.usesmileid.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:23:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.smileidentity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 17:49:50 2027 GMT\n  hsts: null\ndomains:\n- domain: usesmileid.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - openai\n  - slack\n\
  \  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: smileidentity.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smile-identity/security/smile-identity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Identity Verification
- KYC
- KYB
- Biometrics
- Liveness Detection
- Document Verification
- AML
- Fraud Prevention
- Compliance
- Onboarding
- Africa
---
