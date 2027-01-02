---
api_specs:
- filename: click-agents-api-openapi.yml
  format: yaml
  label: Click Agents API
  slug: click-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-agents-api-openapi.yml
- filename: click-byo-credentials-api-openapi.yml
  format: yaml
  label: Click BYO credentials API
  slug: click-byo-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-byo-credentials-api-openapi.yml
- filename: click-files-api-openapi.yml
  format: yaml
  label: Click Files API
  slug: click-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-files-api-openapi.yml
- filename: click-model-catalog-api-openapi.yml
  format: yaml
  label: Click Model catalog API
  slug: click-model-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-model-catalog-api-openapi.yml
- filename: click-platform-api-keys-api-openapi.yml
  format: yaml
  label: Click Platform API keys API
  slug: click-platform-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-platform-api-keys-api-openapi.yml
- filename: click-sessions-api-openapi.yml
  format: yaml
  label: Click Sessions API
  slug: click-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-sessions-api-openapi.yml
- filename: click-skills-api-openapi.yml
  format: yaml
  label: Click Skills API
  slug: click-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-skills-api-openapi.yml
- filename: click-tool-connections-api-openapi.yml
  format: yaml
  label: Click Tool connections API
  slug: click-tool-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-tool-connections-api-openapi.yml
- filename: click-webhooks-api-openapi.yml
  format: yaml
  label: Click Webhooks API
  slug: click-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/click/openapi/click-webhooks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: useclick.ai
  spf: true
hosts:
- cert_expires: Feb 28 01:21:10 2027 GMT
  host: www.useclick.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Click Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Click, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Click
provider_slug: click
slug: click-domain-security
source_filename: click-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.useclick.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 01:21:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: useclick.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/click/security/click-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Managed Agents
- Serverless
---
