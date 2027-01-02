---
api_specs:
- filename: elnora-ai-account-api-openapi.yml
  format: yaml
  label: Elnora AI Account API
  slug: elnora-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-account-api-openapi.yml
- filename: elnora-ai-audit-api-openapi.yml
  format: yaml
  label: Elnora AI Audit API
  slug: elnora-ai-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-audit-api-openapi.yml
- filename: elnora-ai-connectionsoauth-api-openapi.yml
  format: yaml
  label: Elnora AI Connections O Auth API
  slug: elnora-ai-connectionsoauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-connectionsoauth-api-openapi.yml
- filename: elnora-ai-feedback-api-openapi.yml
  format: yaml
  label: Elnora AI Feedback API
  slug: elnora-ai-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-feedback-api-openapi.yml
- filename: elnora-ai-files-api-openapi.yml
  format: yaml
  label: Elnora AI Files API
  slug: elnora-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-files-api-openapi.yml
- filename: elnora-ai-folders-api-openapi.yml
  format: yaml
  label: Elnora AI Folders API
  slug: elnora-ai-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-folders-api-openapi.yml
- filename: elnora-ai-mcpconnections-api-openapi.yml
  format: yaml
  label: Elnora AI MCP Connections API
  slug: elnora-ai-mcpconnections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-mcpconnections-api-openapi.yml
- filename: elnora-ai-organization-api-openapi.yml
  format: yaml
  label: Elnora AI Organization API
  slug: elnora-ai-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-organization-api-openapi.yml
- filename: elnora-ai-organizationinvitation-api-openapi.yml
  format: yaml
  label: Elnora AI Organization Invitation API
  slug: elnora-ai-organizationinvitation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-organizationinvitation-api-openapi.yml
- filename: elnora-ai-organizationlibrary-api-openapi.yml
  format: yaml
  label: Elnora AI Organization Library API
  slug: elnora-ai-organizationlibrary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-organizationlibrary-api-openapi.yml
- filename: elnora-ai-publicinvitation-api-openapi.yml
  format: yaml
  label: Elnora AI Public Invitation API
  slug: elnora-ai-publicinvitation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-publicinvitation-api-openapi.yml
- filename: elnora-ai-search-api-openapi.yml
  format: yaml
  label: Elnora AI Search API
  slug: elnora-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-search-api-openapi.yml
- filename: elnora-ai-tasks-api-openapi.yml
  format: yaml
  label: Elnora AI Tasks API
  slug: elnora-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-tasks-api-openapi.yml
- filename: elnora-ai-version-api-openapi.yml
  format: yaml
  label: Elnora AI Version API
  slug: elnora-ai-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-version-api-openapi.yml
- filename: elnora-ai-api-key-api-openapi.yml
  format: yaml
  label: Elnora AI API Key API
  slug: elnora-ai-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elnora-ai/openapi/elnora-ai-api-key-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: elnora.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Jan 23 16:55:57 2027 GMT
  host: elnora.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: platform.elnora.ai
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
name: Elnora AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elnora AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Elnora AI
provider_slug: elnora-ai
slug: elnora-ai-domain-security
source_filename: elnora-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: elnora.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 16:55:57 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: platform.elnora.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: elnora.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elnora-ai/security/elnora-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Agents
- Lab Automation
- Life Sciences
- Pharma
- CRO
- Research Tools
---
