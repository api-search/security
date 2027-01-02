---
api_specs:
- filename: kortexio-io-api-keys-api-openapi.yml
  format: yaml
  label: Kortexio API keys API
  slug: kortexio-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortexio-io/openapi/kortexio-io-api-keys-api-openapi.yml
- filename: kortexio-io-apps-api-openapi.yml
  format: yaml
  label: Kortexio Apps API
  slug: kortexio-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortexio-io/openapi/kortexio-io-apps-api-openapi.yml
- filename: kortexio-io-billing-api-openapi.yml
  format: yaml
  label: Kortexio Billing API
  slug: kortexio-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortexio-io/openapi/kortexio-io-billing-api-openapi.yml
- filename: kortexio-io-byok-api-openapi.yml
  format: yaml
  label: Kortexio BYOK API
  slug: kortexio-io-byok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortexio-io/openapi/kortexio-io-byok-api-openapi.yml
- filename: kortexio-io-mcp-api-openapi.yml
  format: yaml
  label: Kortexio MCP API
  slug: kortexio-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortexio-io/openapi/kortexio-io-mcp-api-openapi.yml
- filename: kortexio-io-memory-api-openapi.yml
  format: yaml
  label: Kortexio Memory API
  slug: kortexio-io-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortexio-io/openapi/kortexio-io-memory-api-openapi.yml
- filename: kortexio-io-meta-api-openapi.yml
  format: yaml
  label: Kortexio Meta API
  slug: kortexio-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortexio-io/openapi/kortexio-io-meta-api-openapi.yml
- filename: kortexio-io-openai-api-openapi.yml
  format: yaml
  label: Kortexio Open AI API
  slug: kortexio-io-openai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortexio-io/openapi/kortexio-io-openai-api-openapi.yml
- filename: kortexio-io-tenants-api-openapi.yml
  format: yaml
  label: Kortexio Tenants API
  slug: kortexio-io-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortexio-io/openapi/kortexio-io-tenants-api-openapi.yml
- filename: kortexio-io-chat-completions-api-openapi.yml
  format: yaml
  label: Kortexio Chat Completions API
  slug: kortexio-io-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kortexio-io/openapi/kortexio-io-chat-completions-api-openapi.yml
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
  domain: kortexio.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  5 02:53:07 2027 GMT
  host: kortexio.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 02:53:15 2027 GMT
  host: api.kortexio.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Kortexio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kortexio, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kortexio
provider_slug: kortexio-io
slug: kortexio-io-domain-security
source_filename: kortexio-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kortexio.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 02:53:07 2027 GMT\n  hsts: false\n- host: api.kortexio.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 02:53:15 2027 GMT\n  hsts: null\ndomains:\n- domain: kortexio.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kortexio-io/security/kortexio-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Memory
- AI Agents
- LLM
- Europe
---
