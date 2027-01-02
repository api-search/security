---
api_specs:
- filename: flowra-dev-auth-configs-api-openapi.yml
  format: yaml
  label: Flowra Auth Configs API
  slug: flowra-dev-auth-configs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-auth-configs-api-openapi.yml
- filename: flowra-dev-browser-api-openapi.yml
  format: yaml
  label: Flowra Browser API
  slug: flowra-dev-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-browser-api-openapi.yml
- filename: flowra-dev-chat-api-openapi.yml
  format: yaml
  label: Flowra Chat API
  slug: flowra-dev-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-chat-api-openapi.yml
- filename: flowra-dev-connected-accounts-api-openapi.yml
  format: yaml
  label: Flowra Connected Accounts API
  slug: flowra-dev-connected-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-connected-accounts-api-openapi.yml
- filename: flowra-dev-external-users-api-openapi.yml
  format: yaml
  label: Flowra External Users API
  slug: flowra-dev-external-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-external-users-api-openapi.yml
- filename: flowra-dev-file-api-openapi.yml
  format: yaml
  label: Flowra File API
  slug: flowra-dev-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-file-api-openapi.yml
- filename: flowra-dev-knowledge-api-openapi.yml
  format: yaml
  label: Flowra Knowledge API
  slug: flowra-dev-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-knowledge-api-openapi.yml
- filename: flowra-dev-llm-api-openapi.yml
  format: yaml
  label: Flowra LLM API
  slug: flowra-dev-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-llm-api-openapi.yml
- filename: flowra-dev-mcp-api-openapi.yml
  format: yaml
  label: Flowra MCP API
  slug: flowra-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-mcp-api-openapi.yml
- filename: flowra-dev-sandbox-api-openapi.yml
  format: yaml
  label: Flowra Sandbox API
  slug: flowra-dev-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-sandbox-api-openapi.yml
- filename: flowra-dev-skills-api-openapi.yml
  format: yaml
  label: Flowra Skills API
  slug: flowra-dev-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-skills-api-openapi.yml
- filename: flowra-dev-table-api-openapi.yml
  format: yaml
  label: Flowra Table API
  slug: flowra-dev-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-table-api-openapi.yml
- filename: flowra-dev-toolkits-api-openapi.yml
  format: yaml
  label: Flowra Toolkits API
  slug: flowra-dev-toolkits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-toolkits-api-openapi.yml
- filename: flowra-dev-tools-api-openapi.yml
  format: yaml
  label: Flowra Tools API
  slug: flowra-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-tools-api-openapi.yml
- filename: flowra-dev-triggers-api-openapi.yml
  format: yaml
  label: Flowra Triggers API
  slug: flowra-dev-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-triggers-api-openapi.yml
- filename: flowra-dev-usage-api-openapi.yml
  format: yaml
  label: Flowra Usage API
  slug: flowra-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-usage-api-openapi.yml
- filename: flowra-dev-users-api-openapi.yml
  format: yaml
  label: Flowra Users API
  slug: flowra-dev-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-users-api-openapi.yml
- filename: flowra-dev-workflow-agent-api-openapi.yml
  format: yaml
  label: Flowra Workflow & Agent API
  slug: flowra-dev-workflow-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowra-dev/openapi/flowra-dev-workflow-agent-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: flowra.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 21:20:11 2027 GMT
  host: flowra.dev
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Jan 19 20:06:38 2027 GMT
  host: docs.flowra.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Flowra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Flowra, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Flowra
provider_slug: flowra-dev
slug: flowra-dev-domain-security
source_filename: flowra-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: flowra.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 21:20:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.flowra.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 20:06:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: flowra.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/flowra-dev/security/flowra-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Automation
- Workflows
- Low-Code
- Integration
---
