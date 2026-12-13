---
api_specs:
- filename: superserve-ai-activity-api-openapi.yml
  format: yaml
  label: Superserve Activity API
  slug: superserve-ai-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-activity-api-openapi.yml
- filename: superserve-ai-billing-api-openapi.yml
  format: yaml
  label: Superserve Billing API
  slug: superserve-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-billing-api-openapi.yml
- filename: superserve-ai-exec-api-openapi.yml
  format: yaml
  label: Superserve Exec API
  slug: superserve-ai-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-exec-api-openapi.yml
- filename: superserve-ai-files-api-openapi.yml
  format: yaml
  label: Superserve Files API
  slug: superserve-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-files-api-openapi.yml
- filename: superserve-ai-rbac-api-openapi.yml
  format: yaml
  label: Superserve RBAC API
  slug: superserve-ai-rbac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-rbac-api-openapi.yml
- filename: superserve-ai-sandboxes-api-openapi.yml
  format: yaml
  label: Superserve Sandboxes API
  slug: superserve-ai-sandboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-sandboxes-api-openapi.yml
- filename: superserve-ai-secrets-api-openapi.yml
  format: yaml
  label: Superserve Secrets API
  slug: superserve-ai-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-secrets-api-openapi.yml
- filename: superserve-ai-snapshots-api-openapi.yml
  format: yaml
  label: Superserve Snapshots API
  slug: superserve-ai-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-snapshots-api-openapi.yml
- filename: superserve-ai-system-api-openapi.yml
  format: yaml
  label: Superserve System API
  slug: superserve-ai-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-system-api-openapi.yml
- filename: superserve-ai-templates-api-openapi.yml
  format: yaml
  label: Superserve Templates API
  slug: superserve-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-templates-api-openapi.yml
- filename: superserve-ai-volume-attachments-api-openapi.yml
  format: yaml
  label: Superserve Volume Attachments API
  slug: superserve-ai-volume-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-volume-attachments-api-openapi.yml
- filename: superserve-ai-volumes-api-openapi.yml
  format: yaml
  label: Superserve Volumes API
  slug: superserve-ai-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superserve-ai/openapi/superserve-ai-volumes-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: superserve.ai
  spf: false
hosts:
- cert_expires: Jan  1 05:55:12 2027 GMT
  host: www.superserve.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Superserve Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superserve, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Superserve
provider_slug: superserve-ai
slug: superserve-ai-domain-security
source_filename: superserve-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.superserve.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 05:55:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: superserve.ai\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superserve-ai/security/superserve-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Sandbox
- Virtual Machines
- Code Execution
- Developer Tools
- MCP
- Cloud Infrastructure
---
