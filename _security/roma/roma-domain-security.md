---
api_specs:
- filename: roma-agents-api-openapi.yml
  format: yaml
  label: Roma Agents API
  slug: roma-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-agents-api-openapi.yml
- filename: roma-automations-api-openapi.yml
  format: yaml
  label: Roma Automations API
  slug: roma-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-automations-api-openapi.yml
- filename: roma-chats-api-openapi.yml
  format: yaml
  label: Roma Chats API
  slug: roma-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-chats-api-openapi.yml
- filename: roma-context-api-openapi.yml
  format: yaml
  label: Roma Context API
  slug: roma-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-context-api-openapi.yml
- filename: roma-items-api-openapi.yml
  format: yaml
  label: Roma Items API
  slug: roma-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-items-api-openapi.yml
- filename: roma-lists-api-openapi.yml
  format: yaml
  label: Roma Lists API
  slug: roma-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-lists-api-openapi.yml
- filename: roma-memory-api-openapi.yml
  format: yaml
  label: Roma Memory API
  slug: roma-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-memory-api-openapi.yml
- filename: roma-search-api-openapi.yml
  format: yaml
  label: Roma Search API
  slug: roma-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-search-api-openapi.yml
- filename: roma-sharing-api-openapi.yml
  format: yaml
  label: Roma Sharing API
  slug: roma-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-sharing-api-openapi.yml
- filename: roma-trash-api-openapi.yml
  format: yaml
  label: Roma Trash API
  slug: roma-trash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-trash-api-openapi.yml
- filename: roma-triggers-api-openapi.yml
  format: yaml
  label: Roma Triggers API
  slug: roma-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roma/openapi/roma-triggers-api-openapi.yml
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
  domain: roma.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  8 01:48:32 2027 GMT
  host: roma.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Roma Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roma, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Roma
provider_slug: roma
slug: roma-domain-security
source_filename: roma-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roma.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 01:48:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: roma.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roma/security/roma-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Productivity
- Task Management
- AI Agents
- MCP
- Automation
- Notes
- Webhook
---
