---
api_specs:
- filename: onedroid-ai-api-openapi.json
  format: json
  label: Trilix MCP Assistant Api API
  slug: trilix-mcp-assistant-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onedroid-ai/openapi/_original/onedroid-ai-api-openapi.json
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
  domain: onedroid.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 17 14:46:33 2027 GMT
  host: onedroid.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 12:01:35 2027 GMT
  host: docs.onedroid.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 04:57:56 2027 GMT
  host: synapse.onedroid.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: onedroid-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for onedroid-ai, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: onedroid-ai
provider_slug: onedroid-ai
slug: onedroid-ai-domain-security
source_filename: onedroid-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onedroid.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:46:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.onedroid.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 12:01:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: synapse.onedroid.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 04:57:56 2027 GMT\n  hsts: false\ndomains:\n- domain: onedroid.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onedroid-ai/security/onedroid-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Artificial Intelligence
- Testing
- Automation
- End-to-End
---
