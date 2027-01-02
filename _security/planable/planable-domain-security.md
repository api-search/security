---
api_specs:
- filename: planable-campaigns-api-openapi.yml
  format: yaml
  label: Planable Campaigns API
  slug: planable-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planable/openapi/planable-campaigns-api-openapi.yml
- filename: planable-competitors-api-openapi.yml
  format: yaml
  label: Planable Competitors API
  slug: planable-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planable/openapi/planable-competitors-api-openapi.yml
- filename: planable-labels-api-openapi.yml
  format: yaml
  label: Planable Labels API
  slug: planable-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planable/openapi/planable-labels-api-openapi.yml
- filename: planable-media-api-openapi.yml
  format: yaml
  label: Planable Media API
  slug: planable-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planable/openapi/planable-media-api-openapi.yml
- filename: planable-members-api-openapi.yml
  format: yaml
  label: Planable Members API
  slug: planable-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planable/openapi/planable-members-api-openapi.yml
- filename: planable-pages-api-openapi.yml
  format: yaml
  label: Planable Pages API
  slug: planable-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planable/openapi/planable-pages-api-openapi.yml
- filename: planable-posts-api-openapi.yml
  format: yaml
  label: Planable Posts API
  slug: planable-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planable/openapi/planable-posts-api-openapi.yml
- filename: planable-social-listening-api-openapi.yml
  format: yaml
  label: Planable Social Listening API
  slug: planable-social-listening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planable/openapi/planable-social-listening-api-openapi.yml
- filename: planable-stories-api-openapi.yml
  format: yaml
  label: Planable Stories API
  slug: planable-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planable/openapi/planable-stories-api-openapi.yml
- filename: planable-system-api-openapi.yml
  format: yaml
  label: Planable System API
  slug: planable-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planable/openapi/planable-system-api-openapi.yml
- filename: planable-workspaces-api-openapi.yml
  format: yaml
  label: Planable Workspaces API
  slug: planable-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/planable/openapi/planable-workspaces-api-openapi.yml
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
  domain: planable.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - facebook
  - google
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Feb 10 15:43:54 2027 GMT
  host: planable.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: api.planable.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: mcp.planable.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Planable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Planable, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Planable
provider_slug: planable
slug: planable-domain-security
source_filename: planable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: planable.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 15:43:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.planable.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.planable.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: planable.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - facebook\n  - google\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/planable/security/planable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Media
- Content Collaboration
- Approval Workflows
- Social Media Management
- Content Publishing
- Marketing
- Social Media Analytics
- Social Listening
- MCP
- AI Agents
- Agent Skills
---
