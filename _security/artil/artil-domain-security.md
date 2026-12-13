---
api_specs:
- filename: artil-access-api-openapi.yml
  format: yaml
  label: Artil Access API
  slug: artil-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-access-api-openapi.yml
- filename: artil-addresses-api-openapi.yml
  format: yaml
  label: Artil Addresses API
  slug: artil-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-addresses-api-openapi.yml
- filename: artil-agents-api-openapi.yml
  format: yaml
  label: Artil Agents API
  slug: artil-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-agents-api-openapi.yml
- filename: artil-channels-api-openapi.yml
  format: yaml
  label: Artil Channels API
  slug: artil-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-channels-api-openapi.yml
- filename: artil-connections-api-openapi.yml
  format: yaml
  label: Artil Connections API
  slug: artil-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-connections-api-openapi.yml
- filename: artil-events-api-openapi.yml
  format: yaml
  label: Artil Events API
  slug: artil-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-events-api-openapi.yml
- filename: artil-me-api-openapi.yml
  format: yaml
  label: Artil Me API
  slug: artil-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-me-api-openapi.yml
- filename: artil-messages-api-openapi.yml
  format: yaml
  label: Artil Messages API
  slug: artil-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-messages-api-openapi.yml
- filename: artil-team-api-openapi.yml
  format: yaml
  label: Artil Team API
  slug: artil-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-team-api-openapi.yml
- filename: artil-tokens-api-openapi.yml
  format: yaml
  label: Artil Tokens API
  slug: artil-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-tokens-api-openapi.yml
- filename: artil-webhooks-api-openapi.yml
  format: yaml
  label: Artil Webhooks API
  slug: artil-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artil/openapi/artil-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: artil.ai
  spf: true
hosts:
- cert_expires: Jan 17 16:09:44 2027 GMT
  host: artil.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Artil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Artil, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Artil
provider_slug: artil
slug: artil-domain-security
source_filename: artil-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: artil.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 16:09:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: artil.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/artil/security/artil-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Agents
- Email
- SMS
- Messaging
- MCP
- Webhook
- Agent Infrastructure
---
