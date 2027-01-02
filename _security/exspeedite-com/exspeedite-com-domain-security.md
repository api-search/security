---
api_specs:
- filename: exspeedite-com-a2a-api-openapi.yml
  format: yaml
  label: EXSPEEDITE A2a API
  slug: exspeedite-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-a2a-api-openapi.yml
- filename: exspeedite-com-agent-tools-json-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Agent Tools.json API
  slug: exspeedite-com-agent-tools-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-agent-tools-json-api-openapi.yml
- filename: exspeedite-com-agentic-discovery-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Agentic Discovery API
  slug: exspeedite-com-agentic-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-agentic-discovery-api-openapi.yml
- filename: exspeedite-com-ask-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Ask API
  slug: exspeedite-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-ask-api-openapi.yml
- filename: exspeedite-com-carrier-lookup-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Carrier Lookup API
  slug: exspeedite-com-carrier-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-carrier-lookup-api-openapi.yml
- filename: exspeedite-com-data-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Data API
  slug: exspeedite-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-data-api-openapi.yml
- filename: exspeedite-com-entity-profile-json-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Entity Profile.json API
  slug: exspeedite-com-entity-profile-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-entity-profile-json-api-openapi.yml
- filename: exspeedite-com-knowledge-graph-jsonld-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Knowledge Graph.jsonld API
  slug: exspeedite-com-knowledge-graph-jsonld-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-knowledge-graph-jsonld-api-openapi.yml
- filename: exspeedite-com-llms-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Llms API
  slug: exspeedite-com-llms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-llms-api-openapi.yml
- filename: exspeedite-com-lookup-carrier-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Lookup Carrier API
  slug: exspeedite-com-lookup-carrier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-lookup-carrier-api-openapi.yml
- filename: exspeedite-com-mcp-api-openapi.yml
  format: yaml
  label: EXSPEEDITE MCP API
  slug: exspeedite-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-mcp-api-openapi.yml
- filename: exspeedite-com-open-freight-ai-datasets-api-openapi.yml
  format: yaml
  label: EXSPEEDITE Open Freight AI Datasets API
  slug: exspeedite-com-open-freight-ai-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-open-freight-ai-datasets-api-openapi.yml
- filename: exspeedite-com-well-known-api-openapi.yml
  format: yaml
  label: EXSPEEDITE .well Known API
  slug: exspeedite-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exspeedite-com/openapi/exspeedite-com-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: exspeedite.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  4 15:39:37 2027 GMT
  host: exspeedite.com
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
name: EXSPEEDITE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EXSPEEDITE, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EXSPEEDITE
provider_slug: exspeedite-com
slug: exspeedite-com-domain-security
source_filename: exspeedite-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exspeedite.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 15:39:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: exspeedite.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exspeedite-com/security/exspeedite-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Transportation Management System
- Freight
- Logistics
- Trucking
- EDI
- MCP
- A2A
- Open Data
---
