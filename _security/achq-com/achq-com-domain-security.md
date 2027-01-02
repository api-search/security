---
api_specs:
- filename: achq-com-onboarding-api-openapi.yml
  format: yaml
  label: ACHQ Onboarding API
  slug: achq-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/achq-com/openapi/achq-com-onboarding-api-openapi.yml
- filename: achq-com-platform-api-api-openapi.yml
  format: yaml
  label: ACHQ Platform API
  slug: achq-com-platform-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/achq-com/openapi/achq-com-platform-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-30'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: achq.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb  4 09:34:53 2027 GMT
  host: achq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ACHQ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ACHQ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ACHQ
provider_slug: achq-com
slug: achq-com-domain-security
source_filename: achq-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: achq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 09:34:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: achq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/achq-com/security/achq-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ACH
- Payments
- eCheck
- Payment Gateway
- Bank Account Verification
- Tokenization
- Embedded Payments
- Merchant Onboarding
- Fintech
---
