---
api_specs:
- filename: thegastrologer-com-openapi-generated.yml
  format: yaml
  label: The Gastrologer Group API
  slug: thegastrologer-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thegastrologer-com/openapi/_ae-authored/thegastrologer-com-openapi-generated.yml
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
  domain: thegastrologer.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 04:36:47 2027 GMT
  host: thegastrologer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: api.thegastrologer.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: The Gastrologer Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Gastrologer Group, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: The Gastrologer Group
provider_slug: thegastrologer-com
slug: thegastrologer-com-domain-security
source_filename: thegastrologer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thegastrologer.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 04:36:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.thegastrologer.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: thegastrologer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thegastrologer-com/security/thegastrologer-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Health
- Gastroenterology
- Patient Education
- Tools
---
