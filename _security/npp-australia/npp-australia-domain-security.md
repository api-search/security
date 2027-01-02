---
api_specs:
- filename: npp-australia-openapi-generated.yml
  format: yaml
  label: NPP Australia (AP+) API
  slug: npp-australia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/npp-australia/openapi/_ae-authored/npp-australia-openapi-generated.yml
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
  domain: auspayplus.com.au
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - openai
  - slack
  - twilio
hosts:
- cert_expires: Feb 13 00:27:42 2027 GMT
  host: www.auspayplus.com.au
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 19:58:36 2027 GMT
  host: www.developers.auspayplus.com.au
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: NPP Australia (AP+) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NPP Australia (AP+), probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NPP Australia (AP+)
provider_slug: npp-australia
slug: npp-australia-domain-security
source_filename: npp-australia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.auspayplus.com.au\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 00:27:42 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: www.developers.auspayplus.com.au\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 19:58:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: auspayplus.com.au\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - openai\n  - slack\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/npp-australia/security/npp-australia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Australia
- Real-Time Payments
- Account-to-Account
- ISO 20022
- Payment Scheme
- Payment Rails
- PayTo
- PayID
- Open Banking
---
