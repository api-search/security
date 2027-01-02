---
api_specs:
- filename: email-verifier-api-verification-api-openapi.yml
  format: yaml
  label: Email Verifier API Verification API
  slug: email-verifier-api-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/email-verifier-api/openapi/email-verifier-api-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: emailverifierapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Feb  9 19:38:38 2027 GMT
  host: www.emailverifierapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  9 19:38:38 2027 GMT
  host: emailverifierapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Email Verifier API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Email Verifier API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Email Verifier API
provider_slug: email-verifier-api
slug: email-verifier-api-domain-security
source_filename: email-verifier-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.emailverifierapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 19:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: emailverifierapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 19:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: emailverifierapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/email-verifier-api/security/email-verifier-api-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Email Verification
- Deliverability
- SMTP Check
- Bounce Prevention
- Lead Validation
- Disposable Detection
- Spam Trap Detection
- Catch-All Detection
- Greylisting
- Role Account Detection
- Typo Suggestion
- B2B Lead Scoring
---
