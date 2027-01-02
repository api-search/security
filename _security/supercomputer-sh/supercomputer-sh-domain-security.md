---
api_specs:
- filename: supercomputer-sh-openapi-generated.yml
  format: yaml
  label: Supercomputer API
  slug: supercomputer-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/supercomputer-sh/openapi/_ae-authored/supercomputer-sh-openapi-generated.yml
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
  domain: supercomputer.sh
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 13:53:30 2027 GMT
  host: supercomputer.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:40:09 2027 GMT
  host: api.supercomputer.sh
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Supercomputer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Supercomputer, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Supercomputer
provider_slug: supercomputer-sh
slug: supercomputer-sh-domain-security
source_filename: supercomputer-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: supercomputer.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 13:53:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.supercomputer.sh\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:40:09 2027 GMT\n  hsts: null\ndomains:\n- domain: supercomputer.sh\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/supercomputer-sh/security/supercomputer-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- GPU Compute
- AI Agents
- Business inference
---
