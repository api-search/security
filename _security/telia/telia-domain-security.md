---
api_specs:
- filename: telia-listgeographicsite-api-openapi.yml
  format: yaml
  label: Telia Company List Geographic Site API
  slug: telia-listgeographicsite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telia/openapi/telia-listgeographicsite-api-openapi.yml
- filename: telia-retrievegeographicsite-api-openapi.yml
  format: yaml
  label: Telia Company Retrieve Geographic Site API
  slug: telia-retrievegeographicsite-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telia/openapi/telia-retrievegeographicsite-api-openapi.yml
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
  domain: teliacompany.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - atlassian
hosts:
- cert_expires: Mar 25 15:30:11 2027 GMT
  host: www.teliacompany.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 20 07:41:47 2027 GMT
  host: lso.teliacompany.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 18 06:45:42 2027 GMT
  host: camara.teliacompany.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Telia Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Telia Company, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Telia Company
provider_slug: telia
slug: telia-domain-security
source_filename: telia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.teliacompany.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 25 15:30:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: lso.teliacompany.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 20 07:41:47 2027 GMT\n  hsts: null\n- host: camara.teliacompany.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 18 06:45:42 2027 GMT\n  hsts: null\ndomains:\n- domain: teliacompany.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - atlassian\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n \
  \ dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/telia/security/telia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telecommunications
- Sweden
- Nordic
- Baltics
- Mobile Network Operator
- Network APIs
- CAMARA
- Open Gateway
- Messaging
- SMS
- SMPP
- IoT
- 5G
- Broadband
- Identity Verification
- BSS
- OSS
- TM Forum
- MEF
- Standards
---
