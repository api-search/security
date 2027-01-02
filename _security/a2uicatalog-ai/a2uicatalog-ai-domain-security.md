---
api_specs:
- filename: a2uicatalog-ai-catalog-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog Catalog API
  slug: a2uicatalog-ai-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-catalog-api-openapi.yml
- filename: a2uicatalog-ai-compose-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog Compose API
  slug: a2uicatalog-ai-compose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-compose-api-openapi.yml
- filename: a2uicatalog-ai-data-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog Data API
  slug: a2uicatalog-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-data-api-openapi.yml
- filename: a2uicatalog-ai-mcp-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog MCP API
  slug: a2uicatalog-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-mcp-api-openapi.yml
- filename: a2uicatalog-ai-render-api-openapi.yml
  format: yaml
  label: A2UI Atomic Catalog Render API
  slug: a2uicatalog-ai-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2uicatalog-ai/openapi/a2uicatalog-ai-render-api-openapi.yml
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
  domain: a2uicatalog.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 18:01:52 2027 GMT
  host: a2uicatalog.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: A2UI Atomic Catalog Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for A2UI Atomic Catalog, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: A2UI Atomic Catalog
provider_slug: a2uicatalog-ai
slug: a2uicatalog-ai-domain-security
source_filename: a2uicatalog-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: a2uicatalog.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 18:01:52 2027 GMT\n  hsts: false\ndomains:\n- domain: a2uicatalog.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a2uicatalog-ai/security/a2uicatalog-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- A2UI
- Generative UI
- MCP
- AI Agents
- User Interface
- Rendering
- Open Source
---
