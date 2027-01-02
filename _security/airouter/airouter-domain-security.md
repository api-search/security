---
api_specs:
- filename: airouter-ai-router-api-api-openapi.yml
  format: yaml
  label: AI Router AI Router API
  slug: airouter-ai-router-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airouter/openapi/airouter-ai-router-api-api-openapi.yml
- filename: airouter-chat-completions-api-openapi.yml
  format: yaml
  label: AI Router Chat Completions API
  slug: airouter-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airouter/openapi/airouter-chat-completions-api-openapi.yml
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
  domain: airouter.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: airrouter.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 27 14:19:08 2027 GMT
  host: airouter.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: airrouter.io
  https: false
  https_record:
    present: false
- cert_expires: Mar  9 17:12:45 2027 GMT
  host: api.airouter.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AI Router Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Router, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AI Router
provider_slug: airouter
slug: airouter-domain-security
source_filename: airouter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: airouter.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 14:19:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: airrouter.io\n  https_record:\n    present: false\n  https: false\n- host: api.airouter.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 17:12:45 2027 GMT\n  hsts: null\ndomains:\n- domain: airouter.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: airrouter.io\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n \
  \ tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/airouter/security/airouter-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- LLM Cost Optimization
- Model Routing
- Enterprise AI
- Privacy
---
