---
api_specs:
- filename: callbook-ai-calls-api-openapi.yml
  format: yaml
  label: Callbook AI Calls API
  slug: callbook-ai-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callbook-ai/openapi/callbook-ai-calls-api-openapi.yml
- filename: callbook-ai-voice-notes-api-openapi.yml
  format: yaml
  label: Callbook AI Voice Notes API
  slug: callbook-ai-voice-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callbook-ai/openapi/callbook-ai-voice-notes-api-openapi.yml
- filename: callbook-ai-webhooks-api-openapi.yml
  format: yaml
  label: Callbook AI Webhooks API
  slug: callbook-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callbook-ai/openapi/callbook-ai-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: callbook.ai
  spf: true
hosts:
- cert_expires: Apr 15 05:08:51 2027 GMT
  host: callbook.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Callbook AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Callbook AI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Callbook AI
provider_slug: callbook-ai
slug: callbook-ai-domain-security
source_filename: callbook-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: callbook.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 05:08:51 2027 GMT\n  hsts: false\ndomains:\n- domain: callbook.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/callbook-ai/security/callbook-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Collection
- Fintech
---
