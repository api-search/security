---
api_specs:
- filename: chinaapi-ai-openapi-generated.yml
  format: yaml
  label: ChinaAPI API
  slug: chinaapi-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinaapi-ai/openapi/_ae-authored/chinaapi-ai-openapi-generated.yml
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
  domain: chinaapi.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 10:33:35 2027 GMT
  host: chinaapi.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  8 10:33:35 2027 GMT
  host: dash.chinaapi.ai
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 27 11:24:02 2027 GMT
  host: api.chinaapi.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ChinaAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChinaAPI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ChinaAPI
provider_slug: chinaapi-ai
slug: chinaapi-ai-domain-security
source_filename: chinaapi-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chinaapi.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:33:35 2027 GMT\n  hsts: false\n- host: dash.chinaapi.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:33:35 2027 GMT\n  hsts: false\n- host: api.chinaapi.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 11:24:02 2027 GMT\n  hsts: false\ndomains:\n- domain: chinaapi.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chinaapi-ai/security/chinaapi-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- LLM
- API Gateway
- OpenAI-Compatible
- Video Generation
- Image Generation
- Speech
- MCP
- China
---
