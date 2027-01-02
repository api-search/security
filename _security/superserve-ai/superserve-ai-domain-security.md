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
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: superserve.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Jan  1 05:55:12 2027 GMT
  host: www.superserve.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 22:24:21 2027 GMT
  host: docs.superserve.ai
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb  2 03:18:31 2027 GMT
  host: api.superserve.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Superserve Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Superserve, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Superserve
provider_slug: superserve-ai
slug: superserve-ai-domain-security
source_filename: superserve-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.superserve.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 05:55:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.superserve.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 22:24:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.superserve.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:18:31 2027 GMT\n  hsts: null\ndomains:\n- domain: superserve.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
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
