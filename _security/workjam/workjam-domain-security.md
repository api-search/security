---
api_specs:
- filename: workjam-openapi.yml
  format: yaml
  label: WorkJam Website Content API
  slug: workjam-website-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workjam/openapi/workjam-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workjam.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - twilio
hosts:
- cert_expires: Jan 26 07:18:25 2027 GMT
  host: www.workjam.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WorkJam Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WorkJam, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WorkJam
provider_slug: workjam
slug: workjam-domain-security
source_filename: workjam-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.workjam.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 07:18:25 2027 GMT\n  hsts: false\ndomains:\n- domain: workjam.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workjam/security/workjam-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Frontline Workforce
- Employee Communications
- Task Management
- Workforce Management
- Shift Scheduling
- Employee Engagement
- Retail
---
