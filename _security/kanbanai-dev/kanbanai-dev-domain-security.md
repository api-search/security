---
api_specs:
- filename: kanbanai-dev-openapi-generated.yml
  format: yaml
  label: kanbanai-dev API
  slug: kanbanai-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kanbanai-dev/openapi/_ae-authored/kanbanai-dev-openapi-generated.yml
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
  domain: kanbanai.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 21:32:12 2027 GMT
  host: kanbanai.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: kanbanai-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for kanbanai-dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: kanbanai-dev
provider_slug: kanbanai-dev
slug: kanbanai-dev-domain-security
source_filename: kanbanai-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kanbanai.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 21:32:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kanbanai.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kanbanai-dev/security/kanbanai-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Kanban
- Project Management
- AI Assistance
---
