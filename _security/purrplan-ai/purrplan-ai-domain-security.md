---
api_specs:
- filename: purrplan-ai-openapi-generated.yml
  format: yaml
  label: PurrPlan API
  slug: purrplan-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/purrplan-ai/openapi/_ae-authored/purrplan-ai-openapi-generated.yml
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
  domain: purrplan.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 01:37:22 2027 GMT
  host: purrplan.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 07:04:54 2027 GMT
  host: app.purrplan.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PurrPlan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PurrPlan, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PurrPlan
provider_slug: purrplan-ai
slug: purrplan-ai-domain-security
source_filename: purrplan-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: purrplan.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 01:37:22 2027 GMT\n  hsts: false\n- host: app.purrplan.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:04:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: purrplan.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/purrplan-ai/security/purrplan-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Social Media
- Artificial Intelligence
- Automation
- Marketing
- Software-as-a-Service
---
