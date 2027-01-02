---
api_specs:
- filename: tinycommand-account-openapi-generated.yml
  format: yaml
  label: TinyCommand Account & Workspace 9 articles Manage your workspace, team members, credits, bil API
  slug: account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinycommand/openapi/_ae-authored/tinycommand-account-openapi-generated.yml
- filename: tinycommand-core-openapi-generated.yml
  format: yaml
  label: TinyCommand core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinycommand/openapi/_ae-authored/tinycommand-core-openapi-generated.yml
- filename: tinycommand-mcp-openapi-generated.yml
  format: yaml
  label: TinyCommand MCP Server 9 articles Drive your Tiny Command workspace from Claude Desktop, Cur API
  slug: mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinycommand/openapi/_ae-authored/tinycommand-mcp-openapi-generated.yml
- filename: tinycommand-tables-openapi-generated.yml
  format: yaml
  label: TinyCommand TinyTables 40 articles Spreadsheet-database hybrid, with 37 column types, six vi API
  slug: tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinycommand/openapi/_ae-authored/tinycommand-tables-openapi-generated.yml
- filename: tinycommand-workflows-openapi-generated.yml
  format: yaml
  label: TinyCommand TinyWorkflows 96 articles Visual automation builder. Connect apps, add logic, an API
  slug: workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tinycommand/openapi/_ae-authored/tinycommand-workflows-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: tinycommand.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - hubspot
hosts:
- cert_expires: May  3 23:59:59 2027 GMT
  host: tinycommand.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: mcp.tinycommand.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TinyCommand Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TinyCommand, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TinyCommand
provider_slug: tinycommand
slug: tinycommand-domain-security
source_filename: tinycommand-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tinycommand.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.tinycommand.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: tinycommand.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  - hubspot\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tinycommand/security/tinycommand-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Recruiting
- Automation
- Software-as-a-Service
- Artificial Intelligence
---
