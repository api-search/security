---
api_specs:
- filename: tuition-io-openapi-generated.yml
  format: yaml
  label: Tuition.io API
  slug: tuition-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuition-io/openapi/_ae-authored/tuition-io-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tuition.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 02:43:30 2027 GMT
  host: tuition.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tuition.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tuition.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Tuition.io
provider_slug: tuition-io
slug: tuition-io-domain-security
source_filename: tuition-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tuition.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 02:43:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tuition.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tuition-io/security/tuition-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Employer Benefits
- Student Loan Repayment
- Tuition Assistance
- Financial Wellness
- PSLF
- SECURE 2.0
- Education
- HR Technology
---
