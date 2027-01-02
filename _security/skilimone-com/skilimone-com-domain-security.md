---
api_specs:
- filename: skilimone-com-catalog-api-openapi.yml
  format: yaml
  label: Ski Limone Catalog API
  slug: skilimone-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skilimone-com/openapi/skilimone-com-catalog-api-openapi.yml
- filename: skilimone-com-mcp-api-openapi.yml
  format: yaml
  label: Ski Limone MCP API
  slug: skilimone-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skilimone-com/openapi/skilimone-com-mcp-api-openapi.yml
- filename: skilimone-com-search-api-openapi.yml
  format: yaml
  label: Ski Limone Search API
  slug: skilimone-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skilimone-com/openapi/skilimone-com-search-api-openapi.yml
- filename: skilimone-com-snow-api-openapi.yml
  format: yaml
  label: Ski Limone Snow API
  slug: skilimone-com-snow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skilimone-com/openapi/skilimone-com-snow-api-openapi.yml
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
  domain: skilimone.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 01:53:08 2027 GMT
  host: www.skilimone.com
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
name: Ski Limone Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ski Limone, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Ski Limone
provider_slug: skilimone-com
slug: skilimone-com-domain-security
source_filename: skilimone-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.skilimone.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 01:53:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: skilimone.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skilimone-com/security/skilimone-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Travel
- Ski Resorts
- Hospitality
- Weather
- MCP
---
