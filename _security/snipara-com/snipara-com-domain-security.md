---
api_specs:
- filename: snipara-com-admin-api-openapi.yml
  format: yaml
  label: Snipara Admin API
  slug: snipara-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-admin-api-openapi.yml
- filename: snipara-com-document-imports-api-openapi.yml
  format: yaml
  label: Snipara Document Imports API
  slug: snipara-com-document-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-document-imports-api-openapi.yml
- filename: snipara-com-graphify-adapter-api-openapi.yml
  format: yaml
  label: Snipara Graphify Adapter API
  slug: snipara-com-graphify-adapter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-graphify-adapter-api-openapi.yml
- filename: snipara-com-health-api-openapi.yml
  format: yaml
  label: Snipara Health API
  slug: snipara-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-health-api-openapi.yml
- filename: snipara-com-integrator-api-openapi.yml
  format: yaml
  label: Snipara Integrator API
  slug: snipara-com-integrator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-integrator-api-openapi.yml
- filename: snipara-com-knowledge-lifecycle-api-openapi.yml
  format: yaml
  label: Snipara Knowledge Lifecycle API
  slug: snipara-com-knowledge-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-knowledge-lifecycle-api-openapi.yml
- filename: snipara-com-mcp-api-openapi.yml
  format: yaml
  label: Snipara MCP API
  slug: snipara-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-mcp-api-openapi.yml
- filename: snipara-com-mcp-oauth-api-openapi.yml
  format: yaml
  label: Snipara MCP OAuth API
  slug: snipara-com-mcp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-mcp-oauth-api-openapi.yml
- filename: snipara-com-mcp-transport-api-openapi.yml
  format: yaml
  label: Snipara MCP Transport API
  slug: snipara-com-mcp-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-mcp-transport-api-openapi.yml
- filename: snipara-com-memories-api-openapi.yml
  format: yaml
  label: Snipara Memories API
  slug: snipara-com-memories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-memories-api-openapi.yml
- filename: snipara-com-sse-api-openapi.yml
  format: yaml
  label: Snipara SSE API
  slug: snipara-com-sse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snipara-com/openapi/snipara-com-sse-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: snipara.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 11:17:49 2027 GMT
  host: snipara.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 20:57:49 2027 GMT
  host: www.snipara.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 20:57:50 2027 GMT
  host: api.snipara.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Snipara Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Snipara, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Snipara
provider_slug: snipara-com
slug: snipara-com-domain-security
source_filename: snipara-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snipara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 11:17:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.snipara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 20:57:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.snipara.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 20:57:50 2027 GMT\n  hsts: null\ndomains:\n- domain: snipara.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snipara-com/security/snipara-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Developer Tools
- Project Management
- Memory
- Context
---
