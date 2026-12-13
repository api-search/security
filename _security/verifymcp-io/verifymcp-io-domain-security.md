---
api_specs:
- filename: verifymcp-io-change-feeds-api-openapi.yml
  format: yaml
  label: VerifyMCP Change feeds API
  slug: verifymcp-io-change-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifymcp-io/openapi/verifymcp-io-change-feeds-api-openapi.yml
- filename: verifymcp-io-search-api-openapi.yml
  format: yaml
  label: VerifyMCP Search API
  slug: verifymcp-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifymcp-io/openapi/verifymcp-io-search-api-openapi.yml
- filename: verifymcp-io-trust-reports-api-openapi.yml
  format: yaml
  label: VerifyMCP Trust reports API
  slug: verifymcp-io-trust-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifymcp-io/openapi/verifymcp-io-trust-reports-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: true
  domain: verifymcp.io
  spf: true
hosts:
- cert_expires: Jan 20 19:58:01 2027 GMT
  host: verifymcp.io
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VerifyMCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VerifyMCP, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: VerifyMCP
provider_slug: verifymcp-io
slug: verifymcp-io-domain-security
source_filename: verifymcp-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verifymcp.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 19:58:01 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: verifymcp.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verifymcp-io/security/verifymcp-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Security
- MCP
- Directory
- Trust Score
- Beta
---
