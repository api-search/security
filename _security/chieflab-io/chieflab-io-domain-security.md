---
api_specs:
- filename: chieflab-io-connectors-api-openapi.yml
  format: yaml
  label: ChiefLab Connectors API
  slug: chieflab-io-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chieflab-io/openapi/chieflab-io-connectors-api-openapi.yml
- filename: chieflab-io-gtm-api-openapi.yml
  format: yaml
  label: ChiefLab GTM API
  slug: chieflab-io-gtm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chieflab-io/openapi/chieflab-io-gtm-api-openapi.yml
- filename: chieflab-io-mcp-api-openapi.yml
  format: yaml
  label: ChiefLab MCP API
  slug: chieflab-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chieflab-io/openapi/chieflab-io-mcp-api-openapi.yml
- filename: chieflab-io-public-api-openapi.yml
  format: yaml
  label: ChiefLab Public API
  slug: chieflab-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chieflab-io/openapi/chieflab-io-public-api-openapi.yml
- filename: chieflab-io-runs-api-openapi.yml
  format: yaml
  label: ChiefLab Runs API
  slug: chieflab-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chieflab-io/openapi/chieflab-io-runs-api-openapi.yml
- filename: chieflab-io-workspace-api-openapi.yml
  format: yaml
  label: ChiefLab Workspace API
  slug: chieflab-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chieflab-io/openapi/chieflab-io-workspace-api-openapi.yml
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
  domain: chieflab.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 00:36:45 2027 GMT
  host: chieflab.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  6 17:37:53 2027 GMT
  host: api.chieflab.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ChiefLab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChiefLab, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: ChiefLab
provider_slug: chieflab-io
slug: chieflab-io-domain-security
source_filename: chieflab-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chieflab.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:36:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.chieflab.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 17:37:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: chieflab.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chieflab-io/security/chieflab-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- AI Agents
- Growth Marketing
- MCP
- Product Launch
- Marketing Automation
- Approval Workflows
- Developer Tools
---
