---
api_specs:
- filename: oec-sh-api-openapi.json
  format: json
  label: OEC.sh Api API
  slug: oec-sh-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oec-sh/openapi/_original/oec-sh-api-openapi.json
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
  domain: oec.sh
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 24 20:34:19 2027 GMT
  host: oec.sh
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
- cert_expires: Jan 20 06:14:46 2027 GMT
  host: api.oec.sh
  hsts: null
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
name: OpenEduCat Inc. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenEduCat Inc., probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenEduCat Inc.
provider_slug: oec-sh
slug: oec-sh-domain-security
source_filename: oec-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: oec.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 20:34:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.oec.sh\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 06:14:46 2027 GMT\n  hsts: null\ndomains:\n- domain: oec.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/oec-sh/security/oec-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Odoo
- Hosting
- Software-as-a-Service
- Cloud
- Open Source
---
