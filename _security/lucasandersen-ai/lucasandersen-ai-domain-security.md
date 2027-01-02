---
api_specs:
- filename: lucasandersen-ai-basis-api-openapi.yml
  format: yaml
  label: Lucas Andersen Basis API
  slug: lucasandersen-ai-basis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucasandersen-ai/openapi/lucasandersen-ai-basis-api-openapi.yml
- filename: lucasandersen-ai-mcp-api-openapi.yml
  format: yaml
  label: Lucas Andersen MCP API
  slug: lucasandersen-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucasandersen-ai/openapi/lucasandersen-ai-mcp-api-openapi.yml
- filename: lucasandersen-ai-mlp-api-openapi.yml
  format: yaml
  label: Lucas Andersen Mlp API
  slug: lucasandersen-ai-mlp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucasandersen-ai/openapi/lucasandersen-ai-mlp-api-openapi.yml
- filename: lucasandersen-ai-reference-api-openapi.yml
  format: yaml
  label: Lucas Andersen Reference API
  slug: lucasandersen-ai-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lucasandersen-ai/openapi/lucasandersen-ai-reference-api-openapi.yml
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
  domain: lucasandersen.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 03:13:12 2027 GMT
  host: lucasandersen.ai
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
- cert_expires: Mar  1 22:49:20 2027 GMT
  host: api.lucasandersen.ai
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lucas Andersen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lucas Andersen, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lucas Andersen
provider_slug: lucasandersen-ai
slug: lucasandersen-ai-domain-security
source_filename: lucasandersen-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lucasandersen.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 03:13:12 2027 GMT\n  hsts: false\n- host: api.lucasandersen.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 22:49:20 2027 GMT\n  hsts: null\ndomains:\n- domain: lucasandersen.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lucasandersen-ai/security/lucasandersen-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Finance
- Tax
- MLP
- Tools
---
