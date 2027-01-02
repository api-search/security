---
api_specs:
- filename: pauhu-ai-dcat-api-openapi.yml
  format: yaml
  label: Pauhu AI Dcat API
  slug: pauhu-ai-dcat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pauhu-ai/openapi/pauhu-ai-dcat-api-openapi.yml
- filename: pauhu-ai-lds-api-openapi.yml
  format: yaml
  label: Pauhu AI Lds API
  slug: pauhu-ai-lds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pauhu-ai/openapi/pauhu-ai-lds-api-openapi.yml
- filename: pauhu-ai-chat-completions-api-openapi.yml
  format: yaml
  label: Pauhu AI Chat Completions API
  slug: pauhu-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pauhu-ai/openapi/pauhu-ai-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pauhu.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Feb 27 08:54:43 2027 GMT
  host: pauhu.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 00:34:42 2027 GMT
  host: api.pauhu.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Pauhu AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pauhu AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Pauhu AI
provider_slug: pauhu-ai
slug: pauhu-ai-domain-security
source_filename: pauhu-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pauhu.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 08:54:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.pauhu.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:34:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pauhu.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pauhu-ai/security/pauhu-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Knowledge
- Citations
- Machine Learning
- Developer Tools
---
