---
api_specs:
- filename: klarefi-com-openapi-generated.yml
  format: yaml
  label: Klarefi API
  slug: klarefi-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/klarefi-com/openapi/_ae-authored/klarefi-com-openapi-generated.yml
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
  domain: klarefi.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 05:48:20 2027 GMT
  host: klarefi.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 26 20:53:57 2027 GMT
  host: www.klarefi.com
  hsts: true
  hsts_max_age: 63072000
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
- host: app.klarefi.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Klarefi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Klarefi, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Klarefi
provider_slug: klarefi-com
slug: klarefi-com-domain-security
source_filename: klarefi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: klarefi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 05:48:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.klarefi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 20:53:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.klarefi.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: klarefi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n   \
  \ checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/klarefi-com/security/klarefi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Lending
- Mortgage
- Insurance
- Legal
- AI Intake
- Underwriting
---
