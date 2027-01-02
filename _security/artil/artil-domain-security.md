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
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: artil.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - stripe
hosts:
- cert_expires: Jan 17 16:09:44 2027 GMT
  host: artil.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 15:10:24 2027 GMT
  host: docs.artil.ai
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
- cert_expires: Jan 17 16:03:21 2027 GMT
  host: mcp.artil.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Artil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Artil, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Artil
provider_slug: artil
slug: artil-domain-security
source_filename: artil-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: artil.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 16:09:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: docs.artil.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 15:10:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.artil.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 16:03:21 2027 GMT\n  hsts: null\ndomains:\n- domain: artil.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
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
