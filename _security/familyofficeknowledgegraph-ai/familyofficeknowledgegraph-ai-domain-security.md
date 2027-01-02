---
api_specs:
- filename: familyofficeknowledgegraph-ai-facts-json-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph Facts.json API
  slug: familyofficeknowledgegraph-ai-facts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-facts-json-api-openapi.yml
- filename: familyofficeknowledgegraph-ai-family-office-knowledge-graph-the-doors-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph Family Office Knowledge Graph — The Doors API
  slug: familyofficeknowledgegraph-ai-family-office-knowledge-graph-the-doors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-family-office-knowledge-graph-the-doors-api-openapi.yml
- filename: familyofficeknowledgegraph-ai-mcp-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph MCP API
  slug: familyofficeknowledgegraph-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-mcp-api-openapi.yml
- filename: familyofficeknowledgegraph-ai-records-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph Records API
  slug: familyofficeknowledgegraph-ai-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-records-api-openapi.yml
- filename: familyofficeknowledgegraph-ai-resolve-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph Resolve API
  slug: familyofficeknowledgegraph-ai-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-resolve-api-openapi.yml
- filename: familyofficeknowledgegraph-ai-seat-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph Seat API
  slug: familyofficeknowledgegraph-ai-seat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-seat-api-openapi.yml
- filename: familyofficeknowledgegraph-ai-x402-api-openapi.yml
  format: yaml
  label: Family Office Knowledge Graph X402 API
  slug: familyofficeknowledgegraph-ai-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/openapi/familyofficeknowledgegraph-ai-x402-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-17'
    index:
    - alpn:
      - h2
      target: familyofficeknowledgegraph.ai
    published: true
  dnssec: true
  dnssec_validated: true
  domain: familyofficeknowledgegraph.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fo-kg.ai
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 07:20:58 2027 GMT
  host: familyofficeknowledgegraph.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 20:01:36 2027 GMT
  host: mcp.fo-kg.ai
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
- cert_expires: Feb 10 19:59:18 2027 GMT
  host: ae.fo-kg.ai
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Family Office Knowledge Graph Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Family Office Knowledge Graph, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Family Office Knowledge Graph
provider_slug: familyofficeknowledgegraph-ai
slug: familyofficeknowledgegraph-ai-domain-security
source_filename: familyofficeknowledgegraph-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: familyofficeknowledgegraph.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:20:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.fo-kg.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 20:01:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: ae.fo-kg.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 19:59:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: familyofficeknowledgegraph.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\
  \ []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: true\n    index:\n    - target: familyofficeknowledgegraph.ai\n      alpn:\n      - h2\n    agents: []\n- domain: fo-kg.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/familyofficeknowledgegraph-ai/security/familyofficeknowledgegraph-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Data
- Finance
- Graph
- Public Records
- Family Offices
---
