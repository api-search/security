---
api_specs:
- filename: entityindex-ai-entities-api-openapi.yml
  format: yaml
  label: EntityIndex.ai Entities API
  slug: entityindex-ai-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entityindex-ai/openapi/entityindex-ai-entities-api-openapi.yml
- filename: entityindex-ai-index-api-openapi.yml
  format: yaml
  label: EntityIndex.ai Index API
  slug: entityindex-ai-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entityindex-ai/openapi/entityindex-ai-index-api-openapi.yml
- filename: entityindex-ai-mcp-api-openapi.yml
  format: yaml
  label: EntityIndex.ai MCP API
  slug: entityindex-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entityindex-ai/openapi/entityindex-ai-mcp-api-openapi.yml
- filename: entityindex-ai-restaurants-api-openapi.yml
  format: yaml
  label: EntityIndex.ai Restaurants API
  slug: entityindex-ai-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/entityindex-ai/openapi/entityindex-ai-restaurants-api-openapi.yml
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
  domain: entityindex.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 12 15:36:18 2027 GMT
  host: entityindex.ai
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
name: EntityIndex.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EntityIndex.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: EntityIndex.ai
provider_slug: entityindex-ai
slug: entityindex-ai-domain-security
source_filename: entityindex-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: entityindex.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 15:36:18 2027 GMT\n  hsts: false\ndomains:\n- domain: entityindex.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/entityindex-ai/security/entityindex-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Hotels
- Restaurant
- OpenAPI
---
