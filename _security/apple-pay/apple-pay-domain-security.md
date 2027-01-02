---
api_specs:
- filename: apple-pay-merchant-registration-api-openapi.yml
  format: yaml
  label: Apple Pay Merchant Registration API
  slug: apple-pay-merchant-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apple-pay/openapi/apple-pay-merchant-registration-api-openapi.yml
- filename: apple-pay-merchant-validation-api-openapi.yml
  format: yaml
  label: Apple Pay Merchant Validation API
  slug: apple-pay-merchant-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apple-pay/openapi/apple-pay-merchant-validation-api-openapi.yml
- filename: apple-pay-payment-processing-api-openapi.yml
  format: yaml
  label: Apple Pay Payment Processing API
  slug: apple-pay-payment-processing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apple-pay/openapi/apple-pay-payment-processing-api-openapi.yml
- filename: apple-pay-payment-status-api-openapi.yml
  format: yaml
  label: Apple Pay Payment Status API
  slug: apple-pay-payment-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apple-pay/openapi/apple-pay-payment-status-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.apple.com"
  - 0 issuewild "pki.apple.com"
  - 0 iodef "mailto:contact_pki@apple.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apple.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - cisco
  - facebook
  - google
  - miro
  - webex
hosts:
- cert_expires: May 13 17:54:00 2027 GMT
  host: www.apple.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 18:46:03 2027 GMT
  host: developer.apple.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 20 17:36:52 2027 GMT
  host: apple-pay-gateway.apple.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Apple Pay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apple Pay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Apple Pay
provider_slug: apple-pay
slug: apple-pay-domain-security
source_filename: apple-pay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.apple.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 13 17:54:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.apple.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:46:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apple-pay-gateway.apple.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 17:36:52 2027 GMT\n  hsts: null\ndomains:\n- domain: apple.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.apple.com\"\n  - 0 issuewild \"pki.apple.com\"\n  - 0 iodef \"mailto:contact_pki@apple.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - miro\n  - webex\n\
  \  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apple-pay/security/apple-pay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Apple
- Contactless Payments
- Digital Wallet
- E-Commerce
- Mobile Payments
- Payments
---
