---
api_specs:
- filename: rossdata-dev-exports-api-openapi.yml
  format: yaml
  label: Ross Data Exports API
  slug: rossdata-dev-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rossdata-dev/openapi/rossdata-dev-exports-api-openapi.yml
- filename: rossdata-dev-facilities-api-openapi.yml
  format: yaml
  label: Ross Data Facilities API
  slug: rossdata-dev-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rossdata-dev/openapi/rossdata-dev-facilities-api-openapi.yml
- filename: rossdata-dev-graph-api-openapi.yml
  format: yaml
  label: Ross Data Graph API
  slug: rossdata-dev-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rossdata-dev/openapi/rossdata-dev-graph-api-openapi.yml
- filename: rossdata-dev-lineage-api-openapi.yml
  format: yaml
  label: Ross Data Lineage API
  slug: rossdata-dev-lineage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rossdata-dev/openapi/rossdata-dev-lineage-api-openapi.yml
- filename: rossdata-dev-meta-api-openapi.yml
  format: yaml
  label: Ross Data Meta API
  slug: rossdata-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rossdata-dev/openapi/rossdata-dev-meta-api-openapi.yml
- filename: rossdata-dev-programs-api-openapi.yml
  format: yaml
  label: Ross Data Programs API
  slug: rossdata-dev-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rossdata-dev/openapi/rossdata-dev-programs-api-openapi.yml
- filename: rossdata-dev-schema-api-openapi.yml
  format: yaml
  label: Ross Data Schema API
  slug: rossdata-dev-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rossdata-dev/openapi/rossdata-dev-schema-api-openapi.yml
- filename: rossdata-dev-search-api-openapi.yml
  format: yaml
  label: Ross Data Search API
  slug: rossdata-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rossdata-dev/openapi/rossdata-dev-search-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: rossdata.dev
  spf: false
hosts:
- cert_expires: Jan  4 14:46:04 2027 GMT
  host: rossdata.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ross Data Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ross Data, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Ross Data
provider_slug: rossdata-dev
slug: rossdata-dev-domain-security
source_filename: rossdata-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rossdata.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 14:46:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rossdata.dev\n  dnssec: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rossdata-dev/security/rossdata-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Data Dictionary
- ERP
- Open Data
---
