---
api_specs:
- filename: grounded-tools-mcp-transport-api-openapi.yml
  format: yaml
  label: Grounded.tools MCP Transport API
  slug: grounded-tools-mcp-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grounded-tools/openapi/grounded-tools-mcp-transport-api-openapi.yml
- filename: grounded-tools-web-ui-api-openapi.yml
  format: yaml
  label: Grounded.tools Web UI API
  slug: grounded-tools-web-ui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grounded-tools/openapi/grounded-tools-web-ui-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: grounded.tools
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 06:29:08 2027 GMT
  host: grounded.tools
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Grounded.tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Grounded.tools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Grounded.tools
provider_slug: grounded-tools
slug: grounded-tools-domain-security
source_filename: grounded-tools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: grounded.tools\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 06:29:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: grounded.tools\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/grounded-tools/security/grounded-tools-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Developer Tools
- Developers
- Documentation
- Experience
---
