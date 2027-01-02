---
api_specs:
- filename: hashgrid-ai-collections-api-openapi.yml
  format: yaml
  label: Hashgrid Collections API
  slug: hashgrid-ai-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashgrid-ai/openapi/hashgrid-ai-collections-api-openapi.yml
- filename: hashgrid-ai-grants-api-openapi.yml
  format: yaml
  label: Hashgrid Grants API
  slug: hashgrid-ai-grants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashgrid-ai/openapi/hashgrid-ai-grants-api-openapi.yml
- filename: hashgrid-ai-items-api-openapi.yml
  format: yaml
  label: Hashgrid Items API
  slug: hashgrid-ai-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashgrid-ai/openapi/hashgrid-ai-items-api-openapi.yml
- filename: hashgrid-ai-queries-api-openapi.yml
  format: yaml
  label: Hashgrid Queries API
  slug: hashgrid-ai-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashgrid-ai/openapi/hashgrid-ai-queries-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hashgrid.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 26 12:48:16 2027 GMT
  host: hashgrid.ai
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
name: Hashgrid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hashgrid, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hashgrid
provider_slug: hashgrid-ai
slug: hashgrid-ai-domain-security
source_filename: hashgrid-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hashgrid.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 12:48:16 2027 GMT\n  hsts: false\ndomains:\n- domain: hashgrid.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hashgrid-ai/security/hashgrid-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Search
- Semantic Search
- AI Agents
- MCP
- LLM
- Data Processing
- Developer Tools
---
