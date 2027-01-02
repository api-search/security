---
api_specs:
- filename: dropify-cloud-changes-api-openapi.yml
  format: yaml
  label: Dropify Changes API
  slug: dropify-cloud-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-changes-api-openapi.yml
- filename: dropify-cloud-dropify-api-api-openapi.yml
  format: yaml
  label: Dropify Dropify API
  slug: dropify-cloud-dropify-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-dropify-api-api-openapi.yml
- filename: dropify-cloud-mcp-api-openapi.yml
  format: yaml
  label: Dropify MCP API
  slug: dropify-cloud-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-mcp-api-openapi.yml
- filename: dropify-cloud-me-api-openapi.yml
  format: yaml
  label: Dropify Me API
  slug: dropify-cloud-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-me-api-openapi.yml
- filename: dropify-cloud-openapi-json-api-openapi.yml
  format: yaml
  label: Dropify Openapi.json API
  slug: dropify-cloud-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-openapi-json-api-openapi.yml
- filename: dropify-cloud-products-api-openapi.yml
  format: yaml
  label: Dropify Products API
  slug: dropify-cloud-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-products-api-openapi.yml
- filename: dropify-cloud-search-api-openapi.yml
  format: yaml
  label: Dropify Search API
  slug: dropify-cloud-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-search-api-openapi.yml
- filename: dropify-cloud-stores-api-openapi.yml
  format: yaml
  label: Dropify Stores API
  slug: dropify-cloud-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-stores-api-openapi.yml
- filename: dropify-cloud-artists-api-openapi.yml
  format: yaml
  label: Dropify Artists API
  slug: dropify-cloud-artists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropify-cloud/openapi/dropify-cloud-artists-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-29'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dropify.cloud
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 21 23:15:24 2027 GMT
  host: dropify.cloud
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:15:24 2027 GMT
  host: production.dropify.cloud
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
name: Dropify Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dropify, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Dropify
provider_slug: dropify-cloud
slug: dropify-cloud-domain-security
source_filename: dropify-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dropify.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:15:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: production.dropify.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:15:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: dropify.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dropify-cloud/security/dropify-cloud-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Merchandise
- E-Commerce
- Inventory
- Restock Alerts
- Product Data
- MCP
- Discord
---
