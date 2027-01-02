---
api_specs:
- filename: stackdata-io-account-api-openapi.yml
  format: yaml
  label: StackData Account API
  slug: stackdata-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-account-api-openapi.yml
- filename: stackdata-io-auth-api-openapi.yml
  format: yaml
  label: StackData Auth API
  slug: stackdata-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-auth-api-openapi.yml
- filename: stackdata-io-boards-api-openapi.yml
  format: yaml
  label: StackData Boards API
  slug: stackdata-io-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-boards-api-openapi.yml
- filename: stackdata-io-discovery-api-openapi.yml
  format: yaml
  label: StackData Discovery API
  slug: stackdata-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-discovery-api-openapi.yml
- filename: stackdata-io-export-api-openapi.yml
  format: yaml
  label: StackData Export API
  slug: stackdata-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-export-api-openapi.yml
- filename: stackdata-io-mcp-api-openapi.yml
  format: yaml
  label: StackData MCP API
  slug: stackdata-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-mcp-api-openapi.yml
- filename: stackdata-io-resolution-api-openapi.yml
  format: yaml
  label: StackData Resolution API
  slug: stackdata-io-resolution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-resolution-api-openapi.yml
- filename: stackdata-io-stored-tables-api-openapi.yml
  format: yaml
  label: StackData Stored tables API
  slug: stackdata-io-stored-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-stored-tables-api-openapi.yml
- filename: stackdata-io-system-api-openapi.yml
  format: yaml
  label: StackData System API
  slug: stackdata-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-system-api-openapi.yml
- filename: stackdata-io-tariffs-api-openapi.yml
  format: yaml
  label: StackData Tariffs API
  slug: stackdata-io-tariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stackdata-io/openapi/stackdata-io-tariffs-api-openapi.yml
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
  domain: stackdata.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 07:20:48 2027 GMT
  host: stackdata.io
  hsts: true
  hsts_max_age: 31556952
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 06:30:30 2027 GMT
  host: api.stackdata.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: StackData Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StackData, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: StackData
provider_slug: stackdata-io
slug: stackdata-io-domain-security
source_filename: stackdata-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stackdata.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 07:20:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\n- host: api.stackdata.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 06:30:30 2027 GMT\n  hsts: null\ndomains:\n- domain: stackdata.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stackdata-io/security/stackdata-io-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Data
- Public Data
- Government
- Platform
---
