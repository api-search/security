---
api_specs:
- filename: weavz-io-actions-api-openapi.yml
  format: yaml
  label: Weavz Actions API
  slug: weavz-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-actions-api-openapi.yml
- filename: weavz-io-api-keys-api-openapi.yml
  format: yaml
  label: Weavz API Keys API
  slug: weavz-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-api-keys-api-openapi.yml
- filename: weavz-io-approvals-api-openapi.yml
  format: yaml
  label: Weavz Approvals API
  slug: weavz-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-approvals-api-openapi.yml
- filename: weavz-io-computer-sessions-api-openapi.yml
  format: yaml
  label: Weavz Computer Sessions API
  slug: weavz-io-computer-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-computer-sessions-api-openapi.yml
- filename: weavz-io-connect-api-openapi.yml
  format: yaml
  label: Weavz Connect API
  slug: weavz-io-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-connect-api-openapi.yml
- filename: weavz-io-connections-api-openapi.yml
  format: yaml
  label: Weavz Connections API
  slug: weavz-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-connections-api-openapi.yml
- filename: weavz-io-end-users-api-openapi.yml
  format: yaml
  label: Weavz End Users API
  slug: weavz-io-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-end-users-api-openapi.yml
- filename: weavz-io-input-partials-api-openapi.yml
  format: yaml
  label: Weavz Input Partials API
  slug: weavz-io-input-partials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-input-partials-api-openapi.yml
- filename: weavz-io-integrations-api-openapi.yml
  format: yaml
  label: Weavz Integrations API
  slug: weavz-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-integrations-api-openapi.yml
- filename: weavz-io-mcp-servers-api-openapi.yml
  format: yaml
  label: Weavz MCP Servers API
  slug: weavz-io-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-mcp-servers-api-openapi.yml
- filename: weavz-io-skills-api-openapi.yml
  format: yaml
  label: Weavz Skills API
  slug: weavz-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-skills-api-openapi.yml
- filename: weavz-io-triggers-api-openapi.yml
  format: yaml
  label: Weavz Triggers API
  slug: weavz-io-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-triggers-api-openapi.yml
- filename: weavz-io-workspace-integrations-api-openapi.yml
  format: yaml
  label: Weavz Workspace Integrations API
  slug: weavz-io-workspace-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-workspace-integrations-api-openapi.yml
- filename: weavz-io-workspaces-api-openapi.yml
  format: yaml
  label: Weavz Workspaces API
  slug: weavz-io-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weavz-io/openapi/weavz-io-workspaces-api-openapi.yml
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
  domain: weavz.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 18:29:23 2027 GMT
  host: weavz.io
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
- cert_expires: Mar  5 13:30:48 2027 GMT
  host: platform.weavz.io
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Weavz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Weavz, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Weavz
provider_slug: weavz-io
slug: weavz-io-domain-security
source_filename: weavz-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weavz.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:29:23 2027 GMT\n  hsts: false\n- host: platform.weavz.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 13:30:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: weavz.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weavz-io/security/weavz-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Integration
- Platform
- Software-as-a-Service
- Automation
- Company
---
