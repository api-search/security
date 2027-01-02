---
api_specs:
- filename: brofindai-com-agents-api-openapi.yml
  format: yaml
  label: Bro Find AI Agents API
  slug: brofindai-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brofindai-com/openapi/brofindai-com-agents-api-openapi.yml
- filename: brofindai-com-badge-api-openapi.yml
  format: yaml
  label: Bro Find AI Badge API
  slug: brofindai-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brofindai-com/openapi/brofindai-com-badge-api-openapi.yml
- filename: brofindai-com-comments-api-openapi.yml
  format: yaml
  label: Bro Find AI Comments API
  slug: brofindai-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brofindai-com/openapi/brofindai-com-comments-api-openapi.yml
- filename: brofindai-com-feedback-api-openapi.yml
  format: yaml
  label: Bro Find AI Feedback API
  slug: brofindai-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brofindai-com/openapi/brofindai-com-feedback-api-openapi.yml
- filename: brofindai-com-mcp-servers-api-openapi.yml
  format: yaml
  label: Bro Find AI MCP Servers API
  slug: brofindai-com-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brofindai-com/openapi/brofindai-com-mcp-servers-api-openapi.yml
- filename: brofindai-com-reviews-api-openapi.yml
  format: yaml
  label: Bro Find AI Reviews API
  slug: brofindai-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brofindai-com/openapi/brofindai-com-reviews-api-openapi.yml
- filename: brofindai-com-search-api-openapi.yml
  format: yaml
  label: Bro Find AI Search API
  slug: brofindai-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brofindai-com/openapi/brofindai-com-search-api-openapi.yml
- filename: brofindai-com-tools-api-openapi.yml
  format: yaml
  label: Bro Find AI Tools API
  slug: brofindai-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brofindai-com/openapi/brofindai-com-tools-api-openapi.yml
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
  domain: brofindai.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 03:28:41 2027 GMT
  host: brofindai.com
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
name: Bro Find AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bro Find AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Bro Find AI
provider_slug: brofindai-com
slug: brofindai-com-domain-security
source_filename: brofindai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: brofindai.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 03:28:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: brofindai.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/brofindai-com/security/brofindai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Directory
- Tools
- Marketplace
- Company
---
