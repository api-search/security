---
api_specs:
- filename: shinzo-ai-agents-api-openapi.yml
  format: yaml
  label: Shinzo Agents API
  slug: shinzo-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-agents-api-openapi.yml
- filename: shinzo-ai-authentication-api-openapi.yml
  format: yaml
  label: Shinzo Authentication API
  slug: shinzo-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-authentication-api-openapi.yml
- filename: shinzo-ai-general-api-openapi.yml
  format: yaml
  label: Shinzo General API
  slug: shinzo-ai-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-general-api-openapi.yml
- filename: shinzo-ai-provider-keys-api-openapi.yml
  format: yaml
  label: Shinzo Provider Keys API
  slug: shinzo-ai-provider-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-provider-keys-api-openapi.yml
- filename: shinzo-ai-spotlight-api-openapi.yml
  format: yaml
  label: Shinzo Spotlight API
  slug: shinzo-ai-spotlight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-spotlight-api-openapi.yml
- filename: shinzo-ai-telemetry-api-openapi.yml
  format: yaml
  label: Shinzo Telemetry API
  slug: shinzo-ai-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-telemetry-api-openapi.yml
- filename: shinzo-ai-tokens-api-openapi.yml
  format: yaml
  label: Shinzo Tokens API
  slug: shinzo-ai-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shinzo-ai/openapi/shinzo-ai-tokens-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: shinzo.ai
  spf: true
hosts:
- host: shinzo.ai
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Shinzo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Shinzo, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Shinzo
provider_slug: shinzo-ai
slug: shinzo-ai-domain-security
source_filename: shinzo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: shinzo.ai\n  https: false\ndomains:\n- domain: shinzo.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/shinzo-ai/security/shinzo-ai-domain-security.yml
summary_line: DMARC
tags:
- Company
- MCP
- Observability
- AI Agents
- Telemetry
- OpenTelemetry
- Analytics
---
