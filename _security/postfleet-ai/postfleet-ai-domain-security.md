---
api_specs:
- filename: postfleet-ai-comprehend-api-openapi.yml
  format: yaml
  label: Postfleet Comprehend API
  slug: postfleet-ai-comprehend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-comprehend-api-openapi.yml
- filename: postfleet-ai-domains-api-openapi.yml
  format: yaml
  label: Postfleet Domains API
  slug: postfleet-ai-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-domains-api-openapi.yml
- filename: postfleet-ai-drafts-api-openapi.yml
  format: yaml
  label: Postfleet Drafts API
  slug: postfleet-ai-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-drafts-api-openapi.yml
- filename: postfleet-ai-mailboxes-api-openapi.yml
  format: yaml
  label: Postfleet Mailboxes API
  slug: postfleet-ai-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-mailboxes-api-openapi.yml
- filename: postfleet-ai-messages-api-openapi.yml
  format: yaml
  label: Postfleet Messages API
  slug: postfleet-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-messages-api-openapi.yml
- filename: postfleet-ai-send-api-openapi.yml
  format: yaml
  label: Postfleet Send API
  slug: postfleet-ai-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postfleet-ai/openapi/postfleet-ai-send-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: postfleet.ai
  spf: true
hosts:
- cert_expires: Feb  6 02:51:39 2027 GMT
  host: postfleet.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Postfleet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Postfleet, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Postfleet
provider_slug: postfleet-ai
slug: postfleet-ai-domain-security
source_filename: postfleet-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postfleet.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 02:51:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: postfleet.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postfleet-ai/security/postfleet-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Infrastructure
- AI Agents
- JSON Extraction
- Developer Tools
---
