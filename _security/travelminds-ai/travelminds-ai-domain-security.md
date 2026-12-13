---
api_specs:
- filename: travelminds-ai-account-api-openapi.yml
  format: yaml
  label: TravelMindsAI Account API
  slug: travelminds-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-account-api-openapi.yml
- filename: travelminds-ai-agent-api-openapi.yml
  format: yaml
  label: TravelMindsAI Agent API
  slug: travelminds-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-agent-api-openapi.yml
- filename: travelminds-ai-auth-api-openapi.yml
  format: yaml
  label: TravelMindsAI Auth API
  slug: travelminds-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-auth-api-openapi.yml
- filename: travelminds-ai-billing-api-openapi.yml
  format: yaml
  label: TravelMindsAI Billing API
  slug: travelminds-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-billing-api-openapi.yml
- filename: travelminds-ai-data-api-openapi.yml
  format: yaml
  label: TravelMindsAI Data API
  slug: travelminds-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-data-api-openapi.yml
- filename: travelminds-ai-freshness-api-openapi.yml
  format: yaml
  label: TravelMindsAI Freshness API
  slug: travelminds-ai-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-freshness-api-openapi.yml
- filename: travelminds-ai-public-api-openapi.yml
  format: yaml
  label: TravelMindsAI Public API
  slug: travelminds-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/travelminds-ai/openapi/travelminds-ai-public-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: travelminds.ai
  spf: true
hosts:
- cert_expires: Jan 18 14:27:35 2027 GMT
  host: travelminds.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TravelMindsAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TravelMindsAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TravelMindsAI
provider_slug: travelminds-ai
slug: travelminds-ai-domain-security
source_filename: travelminds-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: travelminds.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 14:27:35 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: travelminds.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/travelminds-ai/security/travelminds-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Data
- JSON
- Travel Data
---
