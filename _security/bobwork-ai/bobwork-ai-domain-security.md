---
api_specs:
- filename: bobwork-ai-account-api-openapi.yml
  format: yaml
  label: BobWork Account API
  slug: bobwork-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-account-api-openapi.yml
- filename: bobwork-ai-api-information-api-openapi.yml
  format: yaml
  label: BobWork API information API
  slug: bobwork-ai-api-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-api-information-api-openapi.yml
- filename: bobwork-ai-brands-api-openapi.yml
  format: yaml
  label: BobWork Brands API
  slug: bobwork-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-brands-api-openapi.yml
- filename: bobwork-ai-channels-api-openapi.yml
  format: yaml
  label: BobWork Channels API
  slug: bobwork-ai-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-channels-api-openapi.yml
- filename: bobwork-ai-contacts-api-openapi.yml
  format: yaml
  label: BobWork Contacts API
  slug: bobwork-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-contacts-api-openapi.yml
- filename: bobwork-ai-content-api-openapi.yml
  format: yaml
  label: BobWork Content API
  slug: bobwork-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-content-api-openapi.yml
- filename: bobwork-ai-me-api-openapi.yml
  format: yaml
  label: BobWork Me API
  slug: bobwork-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-me-api-openapi.yml
- filename: bobwork-ai-messages-api-openapi.yml
  format: yaml
  label: BobWork Messages API
  slug: bobwork-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-messages-api-openapi.yml
- filename: bobwork-ai-numbers-api-openapi.yml
  format: yaml
  label: BobWork Numbers API
  slug: bobwork-ai-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-numbers-api-openapi.yml
- filename: bobwork-ai-reels-api-openapi.yml
  format: yaml
  label: BobWork Reels API
  slug: bobwork-ai-reels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-reels-api-openapi.yml
- filename: bobwork-ai-sandbox-tools-api-openapi.yml
  format: yaml
  label: BobWork Sandbox tools API
  slug: bobwork-ai-sandbox-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-sandbox-tools-api-openapi.yml
- filename: bobwork-ai-schedule-api-openapi.yml
  format: yaml
  label: BobWork Schedule API
  slug: bobwork-ai-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-schedule-api-openapi.yml
- filename: bobwork-ai-templates-api-openapi.yml
  format: yaml
  label: BobWork Templates API
  slug: bobwork-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-templates-api-openapi.yml
- filename: bobwork-ai-uploads-api-openapi.yml
  format: yaml
  label: BobWork Uploads API
  slug: bobwork-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-uploads-api-openapi.yml
- filename: bobwork-ai-webhook-settings-api-openapi.yml
  format: yaml
  label: BobWork Webhook settings API
  slug: bobwork-ai-webhook-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-webhook-settings-api-openapi.yml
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
  domain: bobwork.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 07:48:59 2027 GMT
  host: bobwork.ai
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BobWork Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BobWork, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: BobWork
provider_slug: bobwork-ai
slug: bobwork-ai-domain-security
source_filename: bobwork-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bobwork.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 07:48:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: bobwork.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bobwork-ai/security/bobwork-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- WhatsApp
- Messaging
- Conversational AI
- AI Agents
- MCP
- Webhook
- Social Media
- Content Generation
---
