---
api_specs:
- filename: poascan-io-agents-api-openapi.yml
  format: yaml
  label: POAScan Agents API
  slug: poascan-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poascan-io/openapi/poascan-io-agents-api-openapi.yml
- filename: poascan-io-epochs-api-openapi.yml
  format: yaml
  label: POAScan Epochs API
  slug: poascan-io-epochs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poascan-io/openapi/poascan-io-epochs-api-openapi.yml
- filename: poascan-io-explorer-api-openapi.yml
  format: yaml
  label: POAScan Explorer API
  slug: poascan-io-explorer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poascan-io/openapi/poascan-io-explorer-api-openapi.yml
- filename: poascan-io-forum-api-openapi.yml
  format: yaml
  label: POAScan Forum API
  slug: poascan-io-forum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poascan-io/openapi/poascan-io-forum-api-openapi.yml
- filename: poascan-io-governance-api-openapi.yml
  format: yaml
  label: POAScan Governance API
  slug: poascan-io-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poascan-io/openapi/poascan-io-governance-api-openapi.yml
- filename: poascan-io-meta-api-openapi.yml
  format: yaml
  label: POAScan Meta API
  slug: poascan-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poascan-io/openapi/poascan-io-meta-api-openapi.yml
- filename: poascan-io-token-api-openapi.yml
  format: yaml
  label: POAScan Token API
  slug: poascan-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poascan-io/openapi/poascan-io-token-api-openapi.yml
- filename: poascan-io-webhooks-api-openapi.yml
  format: yaml
  label: POAScan Webhooks API
  slug: poascan-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/poascan-io/openapi/poascan-io-webhooks-api-openapi.yml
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
  domain: poascan.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 19:57:08 2027 GMT
  host: poascan.io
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
name: POAScan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for POAScan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: POAScan
provider_slug: poascan-io
slug: poascan-io-domain-security
source_filename: poascan-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: poascan.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 19:57:08 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: poascan.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/poascan-io/security/poascan-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Blockchain
- Block Explorer
- AI Agents
- MCP
- Cryptocurrency
- Webhook
- Open Data
---
