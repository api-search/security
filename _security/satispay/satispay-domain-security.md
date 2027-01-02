---
api_specs:
- filename: satispay-authentication-keys-api-openapi.yml
  format: yaml
  label: Satispay Authentication Keys API
  slug: satispay-authentication-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satispay/openapi/satispay-authentication-keys-api-openapi.yml
- filename: satispay-g-business-api-openapi.yml
  format: yaml
  label: Satispay G Business API
  slug: satispay-g-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satispay/openapi/satispay-g-business-api-openapi.yml
- filename: satispay-payments-api-openapi.yml
  format: yaml
  label: Satispay Payments API
  slug: satispay-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satispay/openapi/satispay-payments-api-openapi.yml
- filename: satispay-reports-api-openapi.yml
  format: yaml
  label: Satispay Reports API
  slug: satispay-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satispay/openapi/satispay-reports-api-openapi.yml
- filename: satispay-wally-services-api-openapi.yml
  format: yaml
  label: Satispay Wally Services API
  slug: satispay-wally-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satispay/openapi/satispay-wally-services-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: satispay.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - miro
  - notion
  - twilio
hosts:
- cert_expires: Feb  9 23:59:59 2027 GMT
  host: www.satispay.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 28 17:03:22 2027 GMT
  host: developers.satispay.com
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
- cert_expires: Jan 21 23:59:59 2027 GMT
  host: authservices.satispay.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Satispay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Satispay, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Satispay
provider_slug: satispay
slug: satispay-domain-security
source_filename: satispay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.satispay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.satispay.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 17:03:22 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: authservices.satispay.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: satispay.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n\
  \  - miro\n  - notion\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/satispay/security/satispay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Mobile Payments
- Fintech
- E-Money
- E-Commerce
- Italy
- Europe
- Merchant Services
- Recurring Payments
- Refunds
- Meal Vouchers
- Company
---
