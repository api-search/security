---
api_specs:
- filename: rubriclock-com-openapi-generated.yml
  format: yaml
  label: RubricLock - Veyra API
  slug: rubriclock-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubriclock-com/openapi/_ae-authored/rubriclock-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-21'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rubriclock.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 07:48:06 2027 GMT
  host: rubriclock.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RubricLock - Veyra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RubricLock - Veyra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: RubricLock - Veyra
provider_slug: rubriclock-com
slug: rubriclock-com-domain-security
source_filename: rubriclock-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rubriclock.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:48:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rubriclock.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rubriclock-com/security/rubriclock-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Text Detection
- Academic Tools
- Assignment Grading
- Exam Prep
- Developers
---
