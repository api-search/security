---
api_specs:
- filename: stuntdouble-io-a2a-api-openapi.yml
  format: yaml
  label: Stunt Double A2a API
  slug: stuntdouble-io-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-a2a-api-openapi.yml
- filename: stuntdouble-io-auth-api-openapi.yml
  format: yaml
  label: Stunt Double Auth API
  slug: stuntdouble-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-auth-api-openapi.yml
- filename: stuntdouble-io-desktop-api-openapi.yml
  format: yaml
  label: Stunt Double Desktop API
  slug: stuntdouble-io-desktop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-desktop-api-openapi.yml
- filename: stuntdouble-io-discovery-api-openapi.yml
  format: yaml
  label: Stunt Double Discovery API
  slug: stuntdouble-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-discovery-api-openapi.yml
- filename: stuntdouble-io-mcp-api-openapi.yml
  format: yaml
  label: Stunt Double MCP API
  slug: stuntdouble-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-mcp-api-openapi.yml
- filename: stuntdouble-io-status-api-openapi.yml
  format: yaml
  label: Stunt Double Status API
  slug: stuntdouble-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stuntdouble-io/openapi/stuntdouble-io-status-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: stuntdouble.io
  spf: true
hosts:
- cert_expires: Jan 19 02:28:18 2027 GMT
  host: stuntdouble.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stunt Double Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stunt Double, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Stunt Double
provider_slug: stuntdouble-io
slug: stuntdouble-io-domain-security
source_filename: stuntdouble-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stuntdouble.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 02:28:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: stuntdouble.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stuntdouble-io/security/stuntdouble-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Product Testing
- User Research
- AI Actors
- Design Tools
- Integration
---
