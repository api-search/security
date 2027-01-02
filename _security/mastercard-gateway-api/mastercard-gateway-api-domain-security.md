---
api_specs:
- filename: mastercard-gateway-api-merchant-api-openapi.yml
  format: yaml
  label: Mastercard Gateway API Merchant API
  slug: mastercard-gateway-api-merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mastercard-gateway-api/openapi/mastercard-gateway-api-merchant-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mastercard.com
  mta_sts: false
  mx: 4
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
  - openai
  - postman
  - slack
hosts:
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: mastercard.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 14 23:59:59 2027 GMT
  host: developer.mastercard.com
  hsts: true
  hsts_max_age: 16070400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  9 23:59:59 2027 GMT
  host: ap-gateway.mastercard.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mastercard Gateway API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mastercard Gateway API, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mastercard Gateway API
provider_slug: mastercard-gateway-api
slug: mastercard-gateway-api-domain-security
source_filename: mastercard-gateway-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mastercard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: null\n- host: developer.mastercard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 14 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 16070400\n- host: ap-gateway.mastercard.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: mastercard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - cisco\n  - facebook\n  - google\n  - openai\n  - postman\n  - slack\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mastercard-gateway-api/security/mastercard-gateway-api-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Credit Cards
- Gateways
- Payment Processing
- Payments
---
