---
api_specs:
- filename: trydock-ai-auth-api-openapi.yml
  format: yaml
  label: Dock Auth API
  slug: trydock-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-auth-api-openapi.yml
- filename: trydock-ai-billing-api-openapi.yml
  format: yaml
  label: Dock Billing API
  slug: trydock-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-billing-api-openapi.yml
- filename: trydock-ai-columns-api-openapi.yml
  format: yaml
  label: Dock Columns API
  slug: trydock-ai-columns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-columns-api-openapi.yml
- filename: trydock-ai-comments-api-openapi.yml
  format: yaml
  label: Dock Comments API
  slug: trydock-ai-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-comments-api-openapi.yml
- filename: trydock-ai-doc-body-api-openapi.yml
  format: yaml
  label: Dock Doc body API
  slug: trydock-ai-doc-body-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-doc-body-api-openapi.yml
- filename: trydock-ai-events-api-openapi.yml
  format: yaml
  label: Dock Events API
  slug: trydock-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-events-api-openapi.yml
- filename: trydock-ai-files-api-openapi.yml
  format: yaml
  label: Dock Files API
  slug: trydock-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-files-api-openapi.yml
- filename: trydock-ai-html-body-api-openapi.yml
  format: yaml
  label: Dock HTML body API
  slug: trydock-ai-html-body-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-html-body-api-openapi.yml
- filename: trydock-ai-keys-api-openapi.yml
  format: yaml
  label: Dock Keys API
  slug: trydock-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-keys-api-openapi.yml
- filename: trydock-ai-members-api-openapi.yml
  format: yaml
  label: Dock Members API
  slug: trydock-ai-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-members-api-openapi.yml
- filename: trydock-ai-referrals-api-openapi.yml
  format: yaml
  label: Dock Referrals API
  slug: trydock-ai-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-referrals-api-openapi.yml
- filename: trydock-ai-rows-api-openapi.yml
  format: yaml
  label: Dock Rows API
  slug: trydock-ai-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-rows-api-openapi.yml
- filename: trydock-ai-sheets-formulas-api-openapi.yml
  format: yaml
  label: Dock Sheets formulas API
  slug: trydock-ai-sheets-formulas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-sheets-formulas-api-openapi.yml
- filename: trydock-ai-support-api-openapi.yml
  format: yaml
  label: Dock Support API
  slug: trydock-ai-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-support-api-openapi.yml
- filename: trydock-ai-surfaces-api-openapi.yml
  format: yaml
  label: Dock Surfaces API
  slug: trydock-ai-surfaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-surfaces-api-openapi.yml
- filename: trydock-ai-webhooks-api-openapi.yml
  format: yaml
  label: Dock Webhooks API
  slug: trydock-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-webhooks-api-openapi.yml
- filename: trydock-ai-workspaces-api-openapi.yml
  format: yaml
  label: Dock Workspaces API
  slug: trydock-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trydock-ai/openapi/trydock-ai-workspaces-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trydock.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 23 03:47:25 2027 GMT
  host: trydock.ai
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
name: Dock Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dock, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Dock
provider_slug: trydock-ai
slug: trydock-ai-domain-security
source_filename: trydock-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trydock.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 23 03:47:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trydock.ai\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trydock-ai/security/trydock-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Business Agents
- Workspace
- Collaboration
- MCP
- Productivity
---
