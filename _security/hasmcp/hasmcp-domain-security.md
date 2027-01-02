---
api_specs:
- filename: hasmcp-providers-api-openapi.yml
  format: yaml
  label: HasMCP Providers API
  slug: hasmcp-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasmcp/openapi/hasmcp-providers-api-openapi.yml
- filename: hasmcp-servers-api-openapi.yml
  format: yaml
  label: HasMCP Servers API
  slug: hasmcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasmcp/openapi/hasmcp-servers-api-openapi.yml
- filename: hasmcp-variables-api-openapi.yml
  format: yaml
  label: HasMCP Variables API
  slug: hasmcp-variables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hasmcp/openapi/hasmcp-variables-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hasmcp.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 20 11:47:25 2027 GMT
  host: hasmcp.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  7 05:59:52 2027 GMT
  host: docs.hasmcp.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.hasmcp.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: HasMCP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HasMCP, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: HasMCP
provider_slug: hasmcp
slug: hasmcp-domain-security
source_filename: hasmcp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hasmcp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 11:47:25 2027 GMT\n  hsts: null\n- host: docs.hasmcp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 05:59:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.hasmcp.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: hasmcp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hasmcp/security/hasmcp-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- No-Code
- Low-Code
- MCP
- API Gateway
---
