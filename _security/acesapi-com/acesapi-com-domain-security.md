---
api_specs:
- filename: acesapi-com-basic-lookup-api-openapi.yml
  format: yaml
  label: acesapi-com Basic lookup API
  slug: acesapi-com-basic-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acesapi-com/openapi/acesapi-com-basic-lookup-api-openapi.yml
- filename: acesapi-com-multi-table-api-openapi.yml
  format: yaml
  label: acesapi-com Multi Table API
  slug: acesapi-com-multi-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acesapi-com/openapi/acesapi-com-multi-table-api-openapi.yml
- filename: acesapi-com-static-reference-api-openapi.yml
  format: yaml
  label: acesapi-com Static reference API
  slug: acesapi-com-static-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acesapi-com/openapi/acesapi-com-static-reference-api-openapi.yml
- filename: acesapi-com-stats-aggregation-api-openapi.yml
  format: yaml
  label: acesapi-com Stats + aggregation API
  slug: acesapi-com-stats-aggregation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acesapi-com/openapi/acesapi-com-stats-aggregation-api-openapi.yml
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
  domain: acesapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 20:16:16 2027 GMT
  host: acesapi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 13:39:22 2027 GMT
  host: mcp.acesapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: acesapi-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for acesapi-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: acesapi-com
provider_slug: acesapi-com
slug: acesapi-com-domain-security
source_filename: acesapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acesapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:16:16 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.acesapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 13:39:22 2027 GMT\n  hsts: null\ndomains:\n- domain: acesapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acesapi-com/security/acesapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Tennis
- Sports
- Data
- MCP
- Rankings
---
