---
api_specs:
- filename: opendata-cat-datasets-api-openapi.yml
  format: yaml
  label: Opendata.cat Datasets API
  slug: opendata-cat-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendata-cat/openapi/opendata-cat-datasets-api-openapi.yml
- filename: opendata-cat-estadistiques-api-openapi.yml
  format: yaml
  label: Opendata.cat Estadistiques API
  slug: opendata-cat-estadistiques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendata-cat/openapi/opendata-cat-estadistiques-api-openapi.yml
- filename: opendata-cat-mcp-api-openapi.yml
  format: yaml
  label: Opendata.cat MCP API
  slug: opendata-cat-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendata-cat/openapi/opendata-cat-mcp-api-openapi.yml
- filename: opendata-cat-portals-api-openapi.yml
  format: yaml
  label: Opendata.cat Portals API
  slug: opendata-cat-portals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opendata-cat/openapi/opendata-cat-portals-api-openapi.yml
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
  domain: opendata.cat
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 19:54:59 2027 GMT
  host: opendata.cat
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Opendata.cat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Opendata.cat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Opendata.cat
provider_slug: opendata-cat
slug: opendata-cat-domain-security
source_filename: opendata-cat-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opendata.cat\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 22 19:54:59 2027 GMT\n  hsts: false\ndomains:\n- domain: opendata.cat\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opendata-cat/security/opendata-cat-domain-security.yml
summary_line: TLSv1.2 · DNSSEC
tags:
- Company
- Open Data
- Non-Profit
- Catalonia
- Transparency
---
