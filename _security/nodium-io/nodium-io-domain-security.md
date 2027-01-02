---
api_specs:
- filename: nodium-io-api-keys-api-openapi.yml
  format: yaml
  label: Nodium API keys API
  slug: nodium-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-api-keys-api-openapi.yml
- filename: nodium-io-billing-api-openapi.yml
  format: yaml
  label: Nodium Billing API
  slug: nodium-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-billing-api-openapi.yml
- filename: nodium-io-broadcasts-api-openapi.yml
  format: yaml
  label: Nodium Broadcasts API
  slug: nodium-io-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-broadcasts-api-openapi.yml
- filename: nodium-io-channels-api-openapi.yml
  format: yaml
  label: Nodium Channels API
  slug: nodium-io-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-channels-api-openapi.yml
- filename: nodium-io-contacts-api-openapi.yml
  format: yaml
  label: Nodium Contacts API
  slug: nodium-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-contacts-api-openapi.yml
- filename: nodium-io-conversations-api-openapi.yml
  format: yaml
  label: Nodium Conversations API
  slug: nodium-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-conversations-api-openapi.yml
- filename: nodium-io-events-api-openapi.yml
  format: yaml
  label: Nodium Events API
  slug: nodium-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-events-api-openapi.yml
- filename: nodium-io-flows-api-openapi.yml
  format: yaml
  label: Nodium Flows API
  slug: nodium-io-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-flows-api-openapi.yml
- filename: nodium-io-media-api-openapi.yml
  format: yaml
  label: Nodium Media API
  slug: nodium-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-media-api-openapi.yml
- filename: nodium-io-messages-api-openapi.yml
  format: yaml
  label: Nodium Messages API
  slug: nodium-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-messages-api-openapi.yml
- filename: nodium-io-sandbox-api-openapi.yml
  format: yaml
  label: Nodium Sandbox API
  slug: nodium-io-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-sandbox-api-openapi.yml
- filename: nodium-io-statistics-api-openapi.yml
  format: yaml
  label: Nodium Statistics API
  slug: nodium-io-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-statistics-api-openapi.yml
- filename: nodium-io-status-api-openapi.yml
  format: yaml
  label: Nodium Status API
  slug: nodium-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-status-api-openapi.yml
- filename: nodium-io-templates-api-openapi.yml
  format: yaml
  label: Nodium Templates API
  slug: nodium-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-templates-api-openapi.yml
- filename: nodium-io-tenants-api-openapi.yml
  format: yaml
  label: Nodium Tenants API
  slug: nodium-io-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-tenants-api-openapi.yml
- filename: nodium-io-webhooks-api-openapi.yml
  format: yaml
  label: Nodium Webhooks API
  slug: nodium-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodium-io/openapi/nodium-io-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: nodium.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Feb  8 04:40:31 2027 GMT
  host: nodium.io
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
name: Nodium Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nodium, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Nodium
provider_slug: nodium-io
slug: nodium-io-domain-security
source_filename: nodium-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nodium.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 04:40:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nodium.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nodium-io/security/nodium-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- WhatsApp
- Messaging
- Conversations
- Webhook
- Templates
- Multi-Tenant
- MCP
---
