---
api_specs:
- filename: lumeta-ai-account-api-openapi.yml
  format: yaml
  label: Lumeta AI Account API
  slug: lumeta-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-account-api-openapi.yml
- filename: lumeta-ai-estimate-api-openapi.yml
  format: yaml
  label: Lumeta AI Estimate API
  slug: lumeta-ai-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-estimate-api-openapi.yml
- filename: lumeta-ai-files-api-openapi.yml
  format: yaml
  label: Lumeta AI Files API
  slug: lumeta-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-files-api-openapi.yml
- filename: lumeta-ai-generations-api-openapi.yml
  format: yaml
  label: Lumeta AI Generations API
  slug: lumeta-ai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-generations-api-openapi.yml
- filename: lumeta-ai-lumeta-api-api-openapi.yml
  format: yaml
  label: Lumeta AI Lumeta API
  slug: lumeta-ai-lumeta-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-lumeta-api-api-openapi.yml
- filename: lumeta-ai-models-api-openapi.yml
  format: yaml
  label: Lumeta AI Models API
  slug: lumeta-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-models-api-openapi.yml
- filename: lumeta-ai-openapi-json-api-openapi.yml
  format: yaml
  label: Lumeta AI Openapi.json API
  slug: lumeta-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-openapi-json-api-openapi.yml
- filename: lumeta-ai-projects-api-openapi.yml
  format: yaml
  label: Lumeta AI Projects API
  slug: lumeta-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-projects-api-openapi.yml
- filename: lumeta-ai-shelves-api-openapi.yml
  format: yaml
  label: Lumeta AI Shelves API
  slug: lumeta-ai-shelves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-shelves-api-openapi.yml
- filename: lumeta-ai-teams-api-openapi.yml
  format: yaml
  label: Lumeta AI Teams API
  slug: lumeta-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-teams-api-openapi.yml
- filename: lumeta-ai-voices-api-openapi.yml
  format: yaml
  label: Lumeta AI Voices API
  slug: lumeta-ai-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-voices-api-openapi.yml
- filename: lumeta-ai-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Lumeta AI Webhook Endpoints API
  slug: lumeta-ai-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-webhook-endpoints-api-openapi.yml
- filename: lumeta-ai-well-known-api-openapi.yml
  format: yaml
  label: Lumeta AI .well Known API
  slug: lumeta-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lumeta-ai/openapi/lumeta-ai-well-known-api-openapi.yml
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
  domain: lumeta.ai
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 18:51:28 2027 GMT
  host: lumeta.ai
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
- cert_expires: Feb 13 18:51:28 2027 GMT
  host: api.lumeta.ai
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lumeta AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lumeta AI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lumeta AI
provider_slug: lumeta-ai
slug: lumeta-ai-domain-security
source_filename: lumeta-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lumeta.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:51:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lumeta.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 18:51:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lumeta.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lumeta-ai/security/lumeta-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Generative AI
- Image
- Video
- Audio
- Platform
---
