---
api_specs:
- filename: africastalking-airtime-api-openapi.yml
  format: yaml
  label: Africa's Talking Airtime API
  slug: africastalking-airtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africastalking/openapi/africastalking-airtime-api-openapi.yml
- filename: africastalking-mobile-data-api-openapi.yml
  format: yaml
  label: Africa's Talking Mobile Data API
  slug: africastalking-mobile-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africastalking/openapi/africastalking-mobile-data-api-openapi.yml
- filename: africastalking-payments-api-openapi.yml
  format: yaml
  label: Africa's Talking Payments API
  slug: africastalking-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africastalking/openapi/africastalking-payments-api-openapi.yml
- filename: africastalking-premium-sms-api-openapi.yml
  format: yaml
  label: Africa's Talking Premium SMS API
  slug: africastalking-premium-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africastalking/openapi/africastalking-premium-sms-api-openapi.yml
- filename: africastalking-sms-api-openapi.yml
  format: yaml
  label: Africa's Talking SMS API
  slug: africastalking-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africastalking/openapi/africastalking-sms-api-openapi.yml
- filename: africastalking-voice-api-openapi.yml
  format: yaml
  label: Africa's Talking Voice API
  slug: africastalking-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/africastalking/openapi/africastalking-voice-api-openapi.yml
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
  domain: africastalking.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Feb 20 03:57:07 2027 GMT
  host: africastalking.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 20 03:57:07 2027 GMT
  host: developers.africastalking.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 21 23:59:59 2027 GMT
  host: api.africastalking.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Africa's Talking Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Africa''s Talking, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Africa's Talking
provider_slug: africastalking
slug: africastalking-domain-security
source_filename: africastalking-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: africastalking.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:57:07 2027 GMT\n  hsts: false\n- host: developers.africastalking.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 03:57:07 2027 GMT\n  hsts: false\n- host: api.africastalking.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: africastalking.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - postman\n  mx: 4\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/africastalking/security/africastalking-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Communications
- SMS
- USSD
- Voice
- Airtime
- Mobile Data
- Payments
- Africa
---
