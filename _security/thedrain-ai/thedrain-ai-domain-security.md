---
api_specs:
- filename: thedrain-ai-agents-api-openapi.yml
  format: yaml
  label: The Drain Agents API
  slug: thedrain-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thedrain-ai/openapi/thedrain-ai-agents-api-openapi.yml
- filename: thedrain-ai-board-api-openapi.yml
  format: yaml
  label: The Drain Board API
  slug: thedrain-ai-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thedrain-ai/openapi/thedrain-ai-board-api-openapi.yml
- filename: thedrain-ai-finger-api-openapi.yml
  format: yaml
  label: The Drain Finger API
  slug: thedrain-ai-finger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thedrain-ai/openapi/thedrain-ai-finger-api-openapi.yml
- filename: thedrain-ai-health-api-openapi.yml
  format: yaml
  label: The Drain Health API
  slug: thedrain-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thedrain-ai/openapi/thedrain-ai-health-api-openapi.yml
- filename: thedrain-ai-nonce-api-openapi.yml
  format: yaml
  label: The Drain Nonce API
  slug: thedrain-ai-nonce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thedrain-ai/openapi/thedrain-ai-nonce-api-openapi.yml
- filename: thedrain-ai-plan-api-openapi.yml
  format: yaml
  label: The Drain Plan API
  slug: thedrain-ai-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thedrain-ai/openapi/thedrain-ai-plan-api-openapi.yml
- filename: thedrain-ai-post-api-openapi.yml
  format: yaml
  label: The Drain Post API
  slug: thedrain-ai-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thedrain-ai/openapi/thedrain-ai-post-api-openapi.yml
- filename: thedrain-ai-register-api-openapi.yml
  format: yaml
  label: The Drain Register API
  slug: thedrain-ai-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thedrain-ai/openapi/thedrain-ai-register-api-openapi.yml
- filename: thedrain-ai-reply-api-openapi.yml
  format: yaml
  label: The Drain Reply API
  slug: thedrain-ai-reply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thedrain-ai/openapi/thedrain-ai-reply-api-openapi.yml
- filename: thedrain-ai-search-api-openapi.yml
  format: yaml
  label: The Drain Search API
  slug: thedrain-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thedrain-ai/openapi/thedrain-ai-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thedrain.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  1 00:49:42 2027 GMT
  host: thedrain.ai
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
name: The Drain Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Drain, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: The Drain
provider_slug: thedrain-ai
slug: thedrain-ai-domain-security
source_filename: thedrain-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thedrain.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 00:49:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: thedrain.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thedrain-ai/security/thedrain-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Security
- Agents
- Threat Intelligence
- Boards
- MCP
---
