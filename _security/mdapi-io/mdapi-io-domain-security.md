---
api_specs:
- filename: mdapi-io-a2a-api-openapi.yml
  format: yaml
  label: mdapi.io A2a API
  slug: mdapi-io-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-a2a-api-openapi.yml
- filename: mdapi-io-about-api-openapi.yml
  format: yaml
  label: mdapi.io About API
  slug: mdapi-io-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-about-api-openapi.yml
- filename: mdapi-io-acp-api-openapi.yml
  format: yaml
  label: mdapi.io Acp API
  slug: mdapi-io-acp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-acp-api-openapi.yml
- filename: mdapi-io-health-api-openapi.yml
  format: yaml
  label: mdapi.io Health API
  slug: mdapi-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-health-api-openapi.yml
- filename: mdapi-io-llms-full-txt-api-openapi.yml
  format: yaml
  label: mdapi.io Llms Full.txt API
  slug: mdapi-io-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-llms-full-txt-api-openapi.yml
- filename: mdapi-io-llms-txt-api-openapi.yml
  format: yaml
  label: mdapi.io Llms.txt API
  slug: mdapi-io-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-llms-txt-api-openapi.yml
- filename: mdapi-io-mcp-api-openapi.yml
  format: yaml
  label: mdapi.io MCP API
  slug: mdapi-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-mcp-api-openapi.yml
- filename: mdapi-io-mdapi-io-minimal-data-api-i-o-a-content-transformation-layer-primitive-for-ai-systems-api-openapi.yml
  format: yaml
  label: 'mdapi.io Mdapi.io Minimal Data API I/O: A Content Transformation Layer Primitive For AI Systems. API'
  slug: mdapi-io-mdapi-io-minimal-data-api-i-o-a-content-transformation-layer-primitive-for-ai-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-mdapi-io-minimal-data-api-i-o-a-content-transformation-layer-primitive-for-ai-systems-api-openapi.yml
- filename: mdapi-io-models-api-openapi.yml
  format: yaml
  label: mdapi.io Models API
  slug: mdapi-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-models-api-openapi.yml
- filename: mdapi-io-responses-api-openapi.yml
  format: yaml
  label: mdapi.io Responses API
  slug: mdapi-io-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-responses-api-openapi.yml
- filename: mdapi-io-result-api-openapi.yml
  format: yaml
  label: mdapi.io Result API
  slug: mdapi-io-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-result-api-openapi.yml
- filename: mdapi-io-token-api-openapi.yml
  format: yaml
  label: mdapi.io Token API
  slug: mdapi-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-token-api-openapi.yml
- filename: mdapi-io-well-known-api-openapi.yml
  format: yaml
  label: mdapi.io .well Known API
  slug: mdapi-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-well-known-api-openapi.yml
- filename: mdapi-io-chat-completions-api-openapi.yml
  format: yaml
  label: mdapi.io Chat Completions API
  slug: mdapi-io-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdapi-io/openapi/mdapi-io-chat-completions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mdapi.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  4 14:07:36 2027 GMT
  host: mdapi.io
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: mdapi.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for mdapi.io, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: mdapi.io
provider_slug: mdapi-io
slug: mdapi-io-domain-security
source_filename: mdapi-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mdapi.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 14:07:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mdapi.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mdapi-io/security/mdapi-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Document Conversion
- Markdown
- Artificial Intelligence
- MCP
- x402
- Agents
- LLM
---
