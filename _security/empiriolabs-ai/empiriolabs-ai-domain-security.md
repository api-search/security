---
api_specs:
- filename: empiriolabs-ai-chatcompletions-api-openapi.yml
  format: yaml
  label: EmpirioLabs AI Chat Completions API
  slug: empiriolabs-ai-chatcompletions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empiriolabs-ai/openapi/empiriolabs-ai-chatcompletions-api-openapi.yml
- filename: empiriolabs-ai-completions-api-openapi.yml
  format: yaml
  label: EmpirioLabs AI Completions API
  slug: empiriolabs-ai-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empiriolabs-ai/openapi/empiriolabs-ai-completions-api-openapi.yml
- filename: empiriolabs-ai-gemini-api-openapi.yml
  format: yaml
  label: EmpirioLabs AI Gemini API
  slug: empiriolabs-ai-gemini-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empiriolabs-ai/openapi/empiriolabs-ai-gemini-api-openapi.yml
- filename: empiriolabs-ai-messages-api-openapi.yml
  format: yaml
  label: EmpirioLabs AI Messages API
  slug: empiriolabs-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empiriolabs-ai/openapi/empiriolabs-ai-messages-api-openapi.yml
- filename: empiriolabs-ai-models-api-openapi.yml
  format: yaml
  label: EmpirioLabs AI Models API
  slug: empiriolabs-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empiriolabs-ai/openapi/empiriolabs-ai-models-api-openapi.yml
- filename: empiriolabs-ai-responses-api-openapi.yml
  format: yaml
  label: EmpirioLabs AI Responses API
  slug: empiriolabs-ai-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/empiriolabs-ai/openapi/empiriolabs-ai-responses-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: empiriolabs.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - microsoft
  - postman
hosts:
- cert_expires: Feb  8 18:31:25 2027 GMT
  host: empiriolabs.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 21:27:53 2027 GMT
  host: docs.empiriolabs.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 24 01:33:21 2027 GMT
  host: api.empiriolabs.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EmpirioLabs AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EmpirioLabs AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: EmpirioLabs AI
provider_slug: empiriolabs-ai
slug: empiriolabs-ai-domain-security
source_filename: empiriolabs-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: empiriolabs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 18:31:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.empiriolabs.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 21:27:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.empiriolabs.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 01:33:21 2027 GMT\n  hsts: null\ndomains:\n- domain: empiriolabs.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - microsoft\n  - postman\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/empiriolabs-ai/security/empiriolabs-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Inference
- Cloud
- Platform
---
