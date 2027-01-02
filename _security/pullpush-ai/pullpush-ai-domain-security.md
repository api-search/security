---
api_specs:
- filename: pullpush-ai-openapi-generated.yml
  format: yaml
  label: PullPush API
  slug: pullpush-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pullpush-ai/openapi/_ae-authored/pullpush-ai-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: pullpush.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 18 04:36:35 2027 GMT
  host: pullpush.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 00:26:32 2027 GMT
  host: api.pullpush.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PullPush Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PullPush, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: PullPush
provider_slug: pullpush-ai
slug: pullpush-ai-domain-security
source_filename: pullpush-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pullpush.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 04:36:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.pullpush.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 00:26:32 2027 GMT\n  hsts: null\ndomains:\n- domain: pullpush.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pullpush-ai/security/pullpush-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Integration
- Artificial Intelligence
- Automation
- Data Sync
- Software-as-a-Service
---
