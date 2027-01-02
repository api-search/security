---
api_specs:
- filename: wideo-automation-api-openapi.yml
  format: yaml
  label: Wideo Automation API
  slug: wideo-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wideo/openapi/wideo-automation-api-openapi.yml
- filename: wideo-batch-api-openapi.yml
  format: yaml
  label: Wideo Batch API
  slug: wideo-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wideo/openapi/wideo-batch-api-openapi.yml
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
  domain: wideo.co
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - openai
hosts:
- cert_expires: Feb 25 15:21:12 2027 GMT
  host: wideo.co
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: automationapi.wideo.co
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Wideo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wideo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wideo
provider_slug: wideo
slug: wideo-domain-security
source_filename: wideo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wideo.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 15:21:12 2027 GMT\n  hsts: false\n- host: automationapi.wideo.co\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: wideo.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wideo/security/wideo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Video
- Video Automation
- Content Creation
- Media
- Marketing
- Templates
- No-Code
---
