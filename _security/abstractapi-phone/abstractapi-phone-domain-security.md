---
api_specs:
- filename: abstractapi-phone-phone-validation-api-openapi.yml
  format: yaml
  label: Abstract API Phone Validation Phone Validation API
  slug: abstractapi-phone-phone-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abstractapi-phone/openapi/abstractapi-phone-phone-validation-api-openapi.yml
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
  domain: abstractapi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Mar  6 13:29:56 2027 GMT
  host: www.abstractapi.com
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
- cert_expires: Mar 16 23:59:59 2027 GMT
  host: phonevalidation.abstractapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Abstract API Phone Validation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Abstract API Phone Validation, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Abstract API Phone Validation
provider_slug: abstractapi-phone
slug: abstractapi-phone-domain-security
source_filename: abstractapi-phone-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.abstractapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 13:29:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: phonevalidation.abstractapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: abstractapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abstractapi-phone/security/abstractapi-phone-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Number Verification
- Phone Validation
- Phone Numbers
- Phone Number Lookup
- Verification
- Carrier Lookup
- Line Type
- Data Validation
---
