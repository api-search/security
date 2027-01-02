---
api_specs:
- filename: tryverifyemail-com-openapi-generated.yml
  format: yaml
  label: tryverifyemail-com API
  slug: tryverifyemail-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryverifyemail-com/openapi/_ae-authored/tryverifyemail-com-openapi-generated.yml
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
  domain: tryverifyemail.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 01:24:05 2027 GMT
  host: tryverifyemail.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 31 10:13:59 2027 GMT
  host: api.tryverifyemail.com
  hsts: false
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: tryverifyemail-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tryverifyemail-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: tryverifyemail-com
provider_slug: tryverifyemail-com
slug: tryverifyemail-com-domain-security
source_filename: tryverifyemail-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tryverifyemail.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 01:24:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.tryverifyemail.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 10:13:59 2027 GMT\n  hsts: false\ndomains:\n- domain: tryverifyemail.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryverifyemail-com/security/tryverifyemail-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Email Verification
- Data Validation
- Deliverability
- Bulk
---
