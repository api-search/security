---
api_specs:
- filename: rnwy-com-agents-api-openapi.yml
  format: yaml
  label: RNWY Agents API
  slug: rnwy-com-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rnwy-com/openapi/rnwy-com-agents-api-openapi.yml
- filename: rnwy-com-identity-api-openapi.yml
  format: yaml
  label: RNWY Identity API
  slug: rnwy-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rnwy-com/openapi/rnwy-com-identity-api-openapi.yml
- filename: rnwy-com-mcp-servers-api-openapi.yml
  format: yaml
  label: RNWY MCP servers API
  slug: rnwy-com-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rnwy-com/openapi/rnwy-com-mcp-servers-api-openapi.yml
- filename: rnwy-com-network-api-openapi.yml
  format: yaml
  label: RNWY Network API
  slug: rnwy-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rnwy-com/openapi/rnwy-com-network-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rnwy.com
  spf: true
hosts:
- cert_expires: Jan  6 09:17:21 2027 GMT
  host: rnwy.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RNWY Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RNWY, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RNWY
provider_slug: rnwy-com
slug: rnwy-com-domain-security
source_filename: rnwy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rnwy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 09:17:21 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rnwy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rnwy-com/security/rnwy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Trust
- Identity
- Reputation
- Blockchain
---
