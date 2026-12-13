---
api_specs:
- filename: argil-assets-api-openapi.yml
  format: yaml
  label: Argil Assets API
  slug: argil-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-assets-api-openapi.yml
- filename: argil-avatars-api-openapi.yml
  format: yaml
  label: Argil Avatars API
  slug: argil-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-avatars-api-openapi.yml
- filename: argil-videos-api-openapi.yml
  format: yaml
  label: Argil Videos API
  slug: argil-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-videos-api-openapi.yml
- filename: argil-voices-api-openapi.yml
  format: yaml
  label: Argil Voices API
  slug: argil-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-voices-api-openapi.yml
- filename: argil-webhooks-api-openapi.yml
  format: yaml
  label: Argil Webhooks API
  slug: argil-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-webhooks-api-openapi.yml
- filename: argil-account-api-openapi.yml
  format: yaml
  label: Argil Account API
  slug: argil-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-account-api-openapi.yml
- filename: argil-apps-api-openapi.yml
  format: yaml
  label: Argil Apps API
  slug: argil-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-apps-api-openapi.yml
- filename: argil-conversations-api-openapi.yml
  format: yaml
  label: Argil Conversations API
  slug: argil-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-conversations-api-openapi.yml
- filename: argil-elements-api-openapi.yml
  format: yaml
  label: Argil Elements API
  slug: argil-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-elements-api-openapi.yml
- filename: argil-generations-api-openapi.yml
  format: yaml
  label: Argil Generations API
  slug: argil-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-generations-api-openapi.yml
- filename: argil-models-api-openapi.yml
  format: yaml
  label: Argil Models API
  slug: argil-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-models-api-openapi.yml
- filename: argil-responses-api-openapi.yml
  format: yaml
  label: Argil Responses API
  slug: argil-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-responses-api-openapi.yml
- filename: argil-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Argil Webhook endpoints API
  slug: argil-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-webhook-endpoints-api-openapi.yml
- filename: argil-webhook-events-api-openapi.yml
  format: yaml
  label: Argil Webhook events API
  slug: argil-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argil/openapi/argil-webhook-events-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: argil.ai
  spf: true
hosts:
- cert_expires: Jan 16 05:50:52 2027 GMT
  host: www.argil.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  3 14:08:27 2027 GMT
  host: docs.argil.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 16 21:26:10 2027 GMT
  host: api.argil.ai
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Argil Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Argil, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Argil
provider_slug: argil
slug: argil-domain-security
source_filename: argil-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.argil.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 05:50:52 2027 GMT\n  hsts: false\n- host: docs.argil.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 14:08:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.argil.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 21:26:10 2027 GMT\n  hsts: null\ndomains:\n- domain: argil.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/argil/security/argil-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video Generation
- Avatars
- Voice Cloning
- Content Automation
---
