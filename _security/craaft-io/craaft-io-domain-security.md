---
api_specs:
- filename: craaft-io-attachments-api-openapi.yml
  format: yaml
  label: craaft Attachments API
  slug: craaft-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-attachments-api-openapi.yml
- filename: craaft-io-board-templates-api-openapi.yml
  format: yaml
  label: craaft Board Templates API
  slug: craaft-io-board-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-board-templates-api-openapi.yml
- filename: craaft-io-cards-api-openapi.yml
  format: yaml
  label: craaft Cards API
  slug: craaft-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-cards-api-openapi.yml
- filename: craaft-io-checklist-api-openapi.yml
  format: yaml
  label: craaft Checklist API
  slug: craaft-io-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-checklist-api-openapi.yml
- filename: craaft-io-columns-api-openapi.yml
  format: yaml
  label: craaft Columns API
  slug: craaft-io-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-columns-api-openapi.yml
- filename: craaft-io-comments-api-openapi.yml
  format: yaml
  label: craaft Comments API
  slug: craaft-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-comments-api-openapi.yml
- filename: craaft-io-imports-api-openapi.yml
  format: yaml
  label: craaft Imports API
  slug: craaft-io-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-imports-api-openapi.yml
- filename: craaft-io-invitations-api-openapi.yml
  format: yaml
  label: craaft Invitations API
  slug: craaft-io-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-invitations-api-openapi.yml
- filename: craaft-io-me-api-openapi.yml
  format: yaml
  label: craaft Me API
  slug: craaft-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-me-api-openapi.yml
- filename: craaft-io-members-api-openapi.yml
  format: yaml
  label: craaft Members API
  slug: craaft-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-members-api-openapi.yml
- filename: craaft-io-milestones-api-openapi.yml
  format: yaml
  label: craaft Milestones API
  slug: craaft-io-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-milestones-api-openapi.yml
- filename: craaft-io-projects-api-openapi.yml
  format: yaml
  label: craaft Projects API
  slug: craaft-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-projects-api-openapi.yml
- filename: craaft-io-public-api-openapi.yml
  format: yaml
  label: craaft Public API
  slug: craaft-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-public-api-openapi.yml
- filename: craaft-io-search-api-openapi.yml
  format: yaml
  label: craaft Search API
  slug: craaft-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-search-api-openapi.yml
- filename: craaft-io-users-api-openapi.yml
  format: yaml
  label: craaft Users API
  slug: craaft-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-users-api-openapi.yml
- filename: craaft-io-version-api-openapi.yml
  format: yaml
  label: craaft Version API
  slug: craaft-io-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-version-api-openapi.yml
- filename: craaft-io-webhooks-api-openapi.yml
  format: yaml
  label: craaft Webhooks API
  slug: craaft-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craaft-io/openapi/craaft-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: craaft.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 06:57:49 2027 GMT
  host: craaft.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: craaft Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for craaft, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: craaft
provider_slug: craaft-io
slug: craaft-io-domain-security
source_filename: craaft-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: craaft.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 06:57:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: craaft.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/craaft-io/security/craaft-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Task Management
- Kanban
- Project Management
- Productivity
- AI Agents
- MCP
- REST API
- Collaboration
---
