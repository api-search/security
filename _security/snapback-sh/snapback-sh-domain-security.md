---
api_specs:
- filename: snapback-sh-agents-api-openapi.yml
  format: yaml
  label: Snapback Agents API
  slug: snapback-sh-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-agents-api-openapi.yml
- filename: snapback-sh-channels-api-openapi.yml
  format: yaml
  label: Snapback Channels API
  slug: snapback-sh-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-channels-api-openapi.yml
- filename: snapback-sh-failure-classes-api-openapi.yml
  format: yaml
  label: Snapback Failure Classes API
  slug: snapback-sh-failure-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-failure-classes-api-openapi.yml
- filename: snapback-sh-health-api-openapi.yml
  format: yaml
  label: Snapback Health API
  slug: snapback-sh-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-health-api-openapi.yml
- filename: snapback-sh-internal-api-openapi.yml
  format: yaml
  label: Snapback Internal API
  slug: snapback-sh-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-internal-api-openapi.yml
- filename: snapback-sh-mcp-api-openapi.yml
  format: yaml
  label: Snapback MCP API
  slug: snapback-sh-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-mcp-api-openapi.yml
- filename: snapback-sh-sources-api-openapi.yml
  format: yaml
  label: Snapback Sources API
  slug: snapback-sh-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-sources-api-openapi.yml
- filename: snapback-sh-status-api-openapi.yml
  format: yaml
  label: Snapback Status API
  slug: snapback-sh-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-status-api-openapi.yml
- filename: snapback-sh-verdicts-api-openapi.yml
  format: yaml
  label: Snapback Verdicts API
  slug: snapback-sh-verdicts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapback-sh/openapi/snapback-sh-verdicts-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: snapback.sh
  spf: true
hosts:
- cert_expires: Jan  5 10:36:52 2027 GMT
  host: snapback.sh
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Snapback Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Snapback, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Snapback
provider_slug: snapback-sh
slug: snapback-sh-domain-security
source_filename: snapback-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: snapback.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 10:36:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: snapback.sh\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/snapback-sh/security/snapback-sh-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- AgentOps
- Debugging
- Monitoring
- MCP
---
