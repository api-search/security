---
api_specs:
- filename: llmrouter-openapi-generated.yml
  format: yaml
  label: LLMrouter.eu API
  slug: llmrouter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/llmrouter/openapi/_ae-authored/llmrouter-openapi-generated.yml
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
  domain: llmrouter.eu
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 06:21:28 2027 GMT
  host: llmrouter.eu
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 15:37:53 2027 GMT
  host: docs.llmrouter.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 14:48:29 2027 GMT
  host: proxy.llmrouter.eu
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: LLMrouter.eu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for LLMrouter.eu, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: LLMrouter.eu
provider_slug: llmrouter
slug: llmrouter-domain-security
source_filename: llmrouter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: llmrouter.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 06:21:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.llmrouter.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 15:37:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: proxy.llmrouter.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:48:29 2027 GMT\n  hsts: null\ndomains:\n- domain: llmrouter.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/llmrouter/security/llmrouter-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Software-as-a-Service
- Security
- EU
---
