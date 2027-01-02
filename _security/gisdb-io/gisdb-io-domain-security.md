---
api_specs:
- filename: gisdb-io-gisdb-api-openapi.yml
  format: yaml
  label: GISDB Gisdb API
  slug: gisdb-io-gisdb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisdb-io/openapi/gisdb-io-gisdb-api-openapi.yml
- filename: gisdb-io-mcp-api-openapi.yml
  format: yaml
  label: GISDB MCP API
  slug: gisdb-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisdb-io/openapi/gisdb-io-mcp-api-openapi.yml
- filename: gisdb-io-oauth-api-openapi.yml
  format: yaml
  label: GISDB OAuth API
  slug: gisdb-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gisdb-io/openapi/gisdb-io-oauth-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: gisdb.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 28 19:07:07 2027 GMT
  host: gisdb.io
  hsts: true
  hsts_max_age: 63072000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GISDB Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GISDB, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=quarantine).'
provider_name: GISDB
provider_slug: gisdb-io
slug: gisdb-io-domain-security
source_filename: gisdb-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: gisdb.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 19:07:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: gisdb.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gisdb-io/security/gisdb-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Property Records
- Real Estate
- GIS
- Leads
- County Data
- MCP
---
