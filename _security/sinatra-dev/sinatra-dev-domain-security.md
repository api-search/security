---
api_specs:
- filename: sinatra-dev-access-api-openapi.yml
  format: yaml
  label: Sinatra Access API
  slug: sinatra-dev-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-access-api-openapi.yml
- filename: sinatra-dev-billing-api-openapi.yml
  format: yaml
  label: Sinatra Billing API
  slug: sinatra-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-billing-api-openapi.yml
- filename: sinatra-dev-connectors-api-openapi.yml
  format: yaml
  label: Sinatra Connectors API
  slug: sinatra-dev-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-connectors-api-openapi.yml
- filename: sinatra-dev-integrations-api-openapi.yml
  format: yaml
  label: Sinatra Integrations API
  slug: sinatra-dev-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-integrations-api-openapi.yml
- filename: sinatra-dev-me-api-openapi.yml
  format: yaml
  label: Sinatra Me API
  slug: sinatra-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-me-api-openapi.yml
- filename: sinatra-dev-messages-api-openapi.yml
  format: yaml
  label: Sinatra Messages API
  slug: sinatra-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-messages-api-openapi.yml
- filename: sinatra-dev-models-api-openapi.yml
  format: yaml
  label: Sinatra Models API
  slug: sinatra-dev-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-models-api-openapi.yml
- filename: sinatra-dev-repositories-api-openapi.yml
  format: yaml
  label: Sinatra Repositories API
  slug: sinatra-dev-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-repositories-api-openapi.yml
- filename: sinatra-dev-subscriptions-api-openapi.yml
  format: yaml
  label: Sinatra Subscriptions API
  slug: sinatra-dev-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-subscriptions-api-openapi.yml
- filename: sinatra-dev-tasks-api-openapi.yml
  format: yaml
  label: Sinatra Tasks API
  slug: sinatra-dev-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-tasks-api-openapi.yml
- filename: sinatra-dev-tickets-api-openapi.yml
  format: yaml
  label: Sinatra Tickets API
  slug: sinatra-dev-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-tickets-api-openapi.yml
- filename: sinatra-dev-workspaces-api-openapi.yml
  format: yaml
  label: Sinatra Workspaces API
  slug: sinatra-dev-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinatra-dev/openapi/sinatra-dev-workspaces-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sinatra.dev
  spf: true
hosts:
- cert_expires: Dec 28 03:38:57 2026 GMT
  host: sinatra.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sinatra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sinatra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sinatra
provider_slug: sinatra-dev
slug: sinatra-dev-domain-security
source_filename: sinatra-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sinatra.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 03:38:57 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sinatra.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sinatra-dev/security/sinatra-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Coding Agents
- Developer Tools
- Pull Requests
- MCP
- Code Review
- Automation
- CLI
---
