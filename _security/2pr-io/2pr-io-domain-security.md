---
api_specs:
- filename: 2pr-io-discovery-api-openapi.yml
  format: yaml
  label: 2pr Discovery API
  slug: 2pr-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2pr-io/openapi/2pr-io-discovery-api-openapi.yml
- filename: 2pr-io-mcp-api-openapi.yml
  format: yaml
  label: 2pr MCP API
  slug: 2pr-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2pr-io/openapi/2pr-io-mcp-api-openapi.yml
- filename: 2pr-io-oauth-api-openapi.yml
  format: yaml
  label: 2pr OAuth API
  slug: 2pr-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/2pr-io/openapi/2pr-io-oauth-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: 2pr.io
  spf: true
hosts:
- cert_expires: Jan 26 22:48:17 2027 GMT
  host: 2pr.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 2pr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 2pr, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 2pr
provider_slug: 2pr-io
slug: 2pr-io-domain-security
source_filename: 2pr-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 2pr.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 22:48:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: 2pr.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/2pr-io/security/2pr-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- LinkedIn
- Marketing
- Automation
- Software-as-a-Service
---
