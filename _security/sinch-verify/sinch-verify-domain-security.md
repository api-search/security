---
api_specs:
- filename: sinch-verify-report-verification-api-openapi.yml
  format: yaml
  label: Sinch Verification API Report Verification API
  slug: sinch-verify-report-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinch-verify/openapi/sinch-verify-report-verification-api-openapi.yml
- filename: sinch-verify-start-verification-api-openapi.yml
  format: yaml
  label: Sinch Verification API Start Verification API
  slug: sinch-verify-start-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinch-verify/openapi/sinch-verify-start-verification-api-openapi.yml
- filename: sinch-verify-verification-status-api-openapi.yml
  format: yaml
  label: Sinch Verification API Verification Status API
  slug: sinch-verify-verification-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinch-verify/openapi/sinch-verify-verification-status-api-openapi.yml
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
  domain: sinch.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - miro
  - postman
  - stripe
hosts:
- cert_expires: Feb  4 21:28:07 2027 GMT
  host: sinch.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 23:06:23 2027 GMT
  host: developers.sinch.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 11 23:59:59 2027 GMT
  host: verification.api.sinch.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sinch Verification API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sinch Verification API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sinch Verification API
provider_slug: sinch-verify
slug: sinch-verify-domain-security
source_filename: sinch-verify-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sinch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 21:28:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.sinch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:06:23 2027 GMT\n  hsts: false\n- host: verification.api.sinch.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sinch.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - miro\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sinch-verify/security/sinch-verify-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Number Verification
- Phone Verification
- OTP
- 2FA
- CPaaS
- SMS Verification
- Flash Call
- Two-Factor Authentication
- Identity Verification
- Sinch
---
