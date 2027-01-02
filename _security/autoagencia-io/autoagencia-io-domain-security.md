---
api_specs:
- filename: autoagencia-io-ad-reports-api-openapi.yml
  format: yaml
  label: AutoAgencia Ad reports API
  slug: autoagencia-io-ad-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-ad-reports-api-openapi.yml
- filename: autoagencia-io-ad-settings-api-openapi.yml
  format: yaml
  label: AutoAgencia Ad settings API
  slug: autoagencia-io-ad-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-ad-settings-api-openapi.yml
- filename: autoagencia-io-ai-assistants-api-openapi.yml
  format: yaml
  label: AutoAgencia AI assistants API
  slug: autoagencia-io-ai-assistants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-ai-assistants-api-openapi.yml
- filename: autoagencia-io-billing-api-openapi.yml
  format: yaml
  label: AutoAgencia Billing API
  slug: autoagencia-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-billing-api-openapi.yml
- filename: autoagencia-io-content-api-openapi.yml
  format: yaml
  label: AutoAgencia Content API
  slug: autoagencia-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-content-api-openapi.yml
- filename: autoagencia-io-conversations-api-openapi.yml
  format: yaml
  label: AutoAgencia Conversations API
  slug: autoagencia-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-conversations-api-openapi.yml
- filename: autoagencia-io-crm-api-openapi.yml
  format: yaml
  label: AutoAgencia CRM API
  slug: autoagencia-io-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-crm-api-openapi.yml
- filename: autoagencia-io-email-verification-api-openapi.yml
  format: yaml
  label: AutoAgencia Email verification API
  slug: autoagencia-io-email-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-email-verification-api-openapi.yml
- filename: autoagencia-io-growth-audience-api-openapi.yml
  format: yaml
  label: AutoAgencia Growth & audience API
  slug: autoagencia-io-growth-audience-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-growth-audience-api-openapi.yml
- filename: autoagencia-io-inbox-api-openapi.yml
  format: yaml
  label: AutoAgencia Inbox API
  slug: autoagencia-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-inbox-api-openapi.yml
- filename: autoagencia-io-invoices-api-openapi.yml
  format: yaml
  label: AutoAgencia Invoices API
  slug: autoagencia-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-invoices-api-openapi.yml
- filename: autoagencia-io-meta-events-api-openapi.yml
  format: yaml
  label: AutoAgencia Meta events API
  slug: autoagencia-io-meta-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-meta-events-api-openapi.yml
- filename: autoagencia-io-sales-api-openapi.yml
  format: yaml
  label: AutoAgencia Sales API
  slug: autoagencia-io-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-sales-api-openapi.yml
- filename: autoagencia-io-support-api-openapi.yml
  format: yaml
  label: AutoAgencia Support API
  slug: autoagencia-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-support-api-openapi.yml
- filename: autoagencia-io-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: AutoAgencia Webhook subscriptions API
  slug: autoagencia-io-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-webhook-subscriptions-api-openapi.yml
- filename: autoagencia-io-workspace-api-openapi.yml
  format: yaml
  label: AutoAgencia Workspace API
  slug: autoagencia-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autoagencia-io/openapi/autoagencia-io-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: autoagencia.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb 19 07:03:20 2027 GMT
  host: autoagencia.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AutoAgencia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AutoAgencia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AutoAgencia
provider_slug: autoagencia-io
slug: autoagencia-io-domain-security
source_filename: autoagencia-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autoagencia.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 07:03:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: autoagencia.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autoagencia-io/security/autoagencia-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Marketing Automation
- AI Agents
- CRM
- Advertising
- WhatsApp
- Invoicing
- Brazil
- MCP
- Software-as-a-Service
---
