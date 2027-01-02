---
api_specs:
- filename: flutch-ai-api-datasets-api-openapi.yml
  format: yaml
  label: Flutch API / Datasets API
  slug: flutch-ai-api-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flutch-ai/openapi/flutch-ai-api-datasets-api-openapi.yml
- filename: flutch-ai-api-external-api-openapi.yml
  format: yaml
  label: Flutch API / External API
  slug: flutch-ai-api-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flutch-ai/openapi/flutch-ai-api-external-api-openapi.yml
- filename: flutch-ai-graph-registry-api-openapi.yml
  format: yaml
  label: Flutch Graph Registry API
  slug: flutch-ai-graph-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flutch-ai/openapi/flutch-ai-graph-registry-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flutch.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
hosts:
- cert_expires: Feb 24 08:36:15 2027 GMT
  host: flutch.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Flutch Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flutch, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Flutch
provider_slug: flutch-ai
slug: flutch-ai-domain-security
source_filename: flutch-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flutch.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 08:36:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flutch.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flutch-ai/security/flutch-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- AI Agents
- Conversational AI
- Customer Service
- Chatbots
- MCP
- LLM Router
---
