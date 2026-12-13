---
api_specs:
- filename: stackscope-dev-breakdown-api-openapi.yml
  format: yaml
  label: stackscope-dev Breakdown API
  slug: stackscope-dev-breakdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-breakdown-api-openapi.yml
- filename: stackscope-dev-export-api-openapi.yml
  format: yaml
  label: stackscope-dev Export API
  slug: stackscope-dev-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-export-api-openapi.yml
- filename: stackscope-dev-launches-api-openapi.yml
  format: yaml
  label: stackscope-dev Launches API
  slug: stackscope-dev-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-launches-api-openapi.yml
- filename: stackscope-dev-lookup-api-openapi.yml
  format: yaml
  label: stackscope-dev Lookup API
  slug: stackscope-dev-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-lookup-api-openapi.yml
- filename: stackscope-dev-status-api-openapi.yml
  format: yaml
  label: stackscope-dev Status API
  slug: stackscope-dev-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-status-api-openapi.yml
- filename: stackscope-dev-tech-api-openapi.yml
  format: yaml
  label: stackscope-dev Tech API
  slug: stackscope-dev-tech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-tech-api-openapi.yml
- filename: stackscope-dev-trends-api-openapi.yml
  format: yaml
  label: stackscope-dev Trends API
  slug: stackscope-dev-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-trends-api-openapi.yml
- filename: stackscope-dev-watches-api-openapi.yml
  format: yaml
  label: stackscope-dev Watches API
  slug: stackscope-dev-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackscope-dev/openapi/stackscope-dev-watches-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    agents: []
    checked: '2026-11-25'
    index:
    - alpn:
      - mcp
      target: mcp.stackscope.dev
    published: true
  dnssec: true
  domain: stackscope.dev
  spf: true
hosts:
- cert_expires: Jan 21 10:04:44 2027 GMT
  host: stackscope.dev
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: stackscope-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for stackscope-dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: stackscope-dev
provider_slug: stackscope-dev
slug: stackscope-dev-domain-security
source_filename: stackscope-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stackscope.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 10:04:44 2027 GMT\n  hsts: null\ndomains:\n- domain: stackscope.dev\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: true\n    index:\n    - target: mcp.stackscope.dev\n      alpn:\n      - mcp\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/stackscope-dev/security/stackscope-dev-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
---
