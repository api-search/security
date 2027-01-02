---
api_specs:
- filename: agentic-atlas-dev-agent-api-openapi.yml
  format: yaml
  label: Agentic Atlas Agent API
  slug: agentic-atlas-dev-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-atlas-dev/openapi/agentic-atlas-dev-agent-api-openapi.yml
- filename: agentic-atlas-dev-cards-api-openapi.yml
  format: yaml
  label: Agentic Atlas Cards API
  slug: agentic-atlas-dev-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-atlas-dev/openapi/agentic-atlas-dev-cards-api-openapi.yml
- filename: agentic-atlas-dev-compare-api-openapi.yml
  format: yaml
  label: Agentic Atlas Compare API
  slug: agentic-atlas-dev-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-atlas-dev/openapi/agentic-atlas-dev-compare-api-openapi.yml
- filename: agentic-atlas-dev-decisions-api-openapi.yml
  format: yaml
  label: Agentic Atlas Decisions API
  slug: agentic-atlas-dev-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-atlas-dev/openapi/agentic-atlas-dev-decisions-api-openapi.yml
- filename: agentic-atlas-dev-glossary-api-openapi.yml
  format: yaml
  label: Agentic Atlas Glossary API
  slug: agentic-atlas-dev-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-atlas-dev/openapi/agentic-atlas-dev-glossary-api-openapi.yml
- filename: agentic-atlas-dev-links-api-openapi.yml
  format: yaml
  label: Agentic Atlas Links API
  slug: agentic-atlas-dev-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-atlas-dev/openapi/agentic-atlas-dev-links-api-openapi.yml
- filename: agentic-atlas-dev-nodes-api-openapi.yml
  format: yaml
  label: Agentic Atlas Nodes API
  slug: agentic-atlas-dev-nodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-atlas-dev/openapi/agentic-atlas-dev-nodes-api-openapi.yml
- filename: agentic-atlas-dev-orient-api-openapi.yml
  format: yaml
  label: Agentic Atlas Orient API
  slug: agentic-atlas-dev-orient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-atlas-dev/openapi/agentic-atlas-dev-orient-api-openapi.yml
- filename: agentic-atlas-dev-resolve-api-openapi.yml
  format: yaml
  label: Agentic Atlas Resolve API
  slug: agentic-atlas-dev-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-atlas-dev/openapi/agentic-atlas-dev-resolve-api-openapi.yml
- filename: agentic-atlas-dev-search-api-openapi.yml
  format: yaml
  label: Agentic Atlas Search API
  slug: agentic-atlas-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-atlas-dev/openapi/agentic-atlas-dev-search-api-openapi.yml
- filename: agentic-atlas-dev-tour-api-openapi.yml
  format: yaml
  label: Agentic Atlas Tour API
  slug: agentic-atlas-dev-tour-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-atlas-dev/openapi/agentic-atlas-dev-tour-api-openapi.yml
- filename: agentic-atlas-dev-tree-api-openapi.yml
  format: yaml
  label: Agentic Atlas Tree API
  slug: agentic-atlas-dev-tree-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentic-atlas-dev/openapi/agentic-atlas-dev-tree-api-openapi.yml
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
  domain: agentic-atlas.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 00:29:18 2027 GMT
  host: agentic-atlas.dev
  hsts: true
  hsts_max_age: 63072000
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
name: Agentic Atlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agentic Atlas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Agentic Atlas
provider_slug: agentic-atlas-dev
slug: agentic-atlas-dev-domain-security
source_filename: agentic-atlas-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agentic-atlas.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 00:29:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: agentic-atlas.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agentic-atlas-dev/security/agentic-atlas-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Agentic Systems
- AI Patterns
- MCP
- OpenAPI
---
