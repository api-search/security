---
api_specs:
- filename: quadratic-agent-connections-api-openapi.yml
  format: yaml
  label: Quadratic Agent Connections API
  slug: quadratic-agent-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-agent-connections-api-openapi.yml
- filename: quadratic-auth-api-openapi.yml
  format: yaml
  label: Quadratic Auth API
  slug: quadratic-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-auth-api-openapi.yml
- filename: quadratic-cells-api-openapi.yml
  format: yaml
  label: Quadratic Cells API
  slug: quadratic-cells-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-cells-api-openapi.yml
- filename: quadratic-columns-and-rows-api-openapi.yml
  format: yaml
  label: Quadratic Columns and rows API
  slug: quadratic-columns-and-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-columns-and-rows-api-openapi.yml
- filename: quadratic-conditional-formats-api-openapi.yml
  format: yaml
  label: Quadratic Conditional formats API
  slug: quadratic-conditional-formats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-conditional-formats-api-openapi.yml
- filename: quadratic-connections-api-openapi.yml
  format: yaml
  label: Quadratic Connections API
  slug: quadratic-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-connections-api-openapi.yml
- filename: quadratic-context-outline-search-api-openapi.yml
  format: yaml
  label: Quadratic Context, outline, search API
  slug: quadratic-context-outline-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-context-outline-search-api-openapi.yml
- filename: quadratic-documentation-api-openapi.yml
  format: yaml
  label: Quadratic Documentation API
  slug: quadratic-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-documentation-api-openapi.yml
- filename: quadratic-files-api-openapi.yml
  format: yaml
  label: Quadratic Files API
  slug: quadratic-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-files-api-openapi.yml
- filename: quadratic-health-api-openapi.yml
  format: yaml
  label: Quadratic Health API
  slug: quadratic-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-health-api-openapi.yml
- filename: quadratic-history-api-openapi.yml
  format: yaml
  label: Quadratic History API
  slug: quadratic-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-history-api-openapi.yml
- filename: quadratic-sheets-api-openapi.yml
  format: yaml
  label: Quadratic Sheets API
  slug: quadratic-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-sheets-api-openapi.yml
- filename: quadratic-tables-api-openapi.yml
  format: yaml
  label: Quadratic Tables API
  slug: quadratic-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-tables-api-openapi.yml
- filename: quadratic-validations-api-openapi.yml
  format: yaml
  label: Quadratic Validations API
  slug: quadratic-validations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quadratic/openapi/quadratic-validations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: quadratichq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 17 10:36:20 2027 GMT
  host: www.quadratichq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 16 23:59:59 2027 GMT
  host: developer-api.quadratichq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Quadratic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quadratic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Quadratic
provider_slug: quadratic
slug: quadratic-domain-security
source_filename: quadratic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quadratichq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 10:36:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer-api.quadratichq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: quadratichq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quadratic/security/quadratic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Spreadsheets
- Analytics
- Data
- Developer Tools
- MCP
- Productivity
---
