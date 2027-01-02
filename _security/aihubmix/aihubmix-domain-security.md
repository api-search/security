---
api_specs:
- filename: aihubmix-aihubmix-unified-api-api-openapi.yml
  format: yaml
  label: AIHubMix AIHubMix Unified API
  slug: aihubmix-aihubmix-unified-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihubmix/openapi/aihubmix-aihubmix-unified-api-api-openapi.yml
- filename: aihubmix-anthropic-compatible-api-openapi.yml
  format: yaml
  label: AIHubMix Anthropic Compatible API
  slug: aihubmix-anthropic-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihubmix/openapi/aihubmix-anthropic-compatible-api-openapi.yml
- filename: aihubmix-google-vertex-ai-compatible-api-openapi.yml
  format: yaml
  label: AIHubMix Google Vertex AI Compatible API
  slug: aihubmix-google-vertex-ai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihubmix/openapi/aihubmix-google-vertex-ai-compatible-api-openapi.yml
- filename: aihubmix-openai-compatible-api-openapi.yml
  format: yaml
  label: AIHubMix OpenAI Compatible API
  slug: aihubmix-openai-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aihubmix/openapi/aihubmix-openai-compatible-api-openapi.yml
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
  domain: aihubmix.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: inferera.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 30 19:22:43 2027 GMT
  host: aihubmix.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 20:39:47 2027 GMT
  host: docs.aihubmix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 18:12:50 2027 GMT
  host: api.inferera.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AIHubMix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AIHubMix, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AIHubMix
provider_slug: aihubmix
slug: aihubmix-domain-security
source_filename: aihubmix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aihubmix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 19:22:43 2027 GMT\n  hsts: false\n- host: docs.aihubmix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 20:39:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.inferera.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:12:50 2027 GMT\n  hsts: false\ndomains:\n- domain: aihubmix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: inferera.com\n  dnssec: false\n  dnssec_validated:\
  \ false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aihubmix/security/aihubmix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- LLM
- Model Routing
- AI Gateway
- Generative AI
- MCP
---
