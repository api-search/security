---
api_specs:
- filename: rastro-activities-api-openapi.yml
  format: yaml
  label: Rastro Activities API
  slug: rastro-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-activities-api-openapi.yml
- filename: rastro-catalog-activities-api-openapi.yml
  format: yaml
  label: Rastro Catalog Activities API
  slug: rastro-catalog-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-catalog-activities-api-openapi.yml
- filename: rastro-catalog-schemas-api-openapi.yml
  format: yaml
  label: Rastro Catalog Schemas API
  slug: rastro-catalog-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-catalog-schemas-api-openapi.yml
- filename: rastro-catalog-snapshots-api-openapi.yml
  format: yaml
  label: Rastro Catalog Snapshots API
  slug: rastro-catalog-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-catalog-snapshots-api-openapi.yml
- filename: rastro-catalog-taxonomies-api-openapi.yml
  format: yaml
  label: Rastro Catalog Taxonomies API
  slug: rastro-catalog-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-catalog-taxonomies-api-openapi.yml
- filename: rastro-catalogs-api-openapi.yml
  format: yaml
  label: Rastro Catalogs API
  slug: rastro-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-catalogs-api-openapi.yml
- filename: rastro-enrich-api-openapi.yml
  format: yaml
  label: Rastro Enrich API
  slug: rastro-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-enrich-api-openapi.yml
- filename: rastro-flows-api-openapi.yml
  format: yaml
  label: Rastro Flows API
  slug: rastro-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rastro/openapi/rastro-flows-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rastro.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 21 21:51:26 2027 GMT
  host: rastro.ai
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
name: Rastro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rastro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Rastro
provider_slug: rastro
slug: rastro-domain-security
source_filename: rastro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rastro.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 21:51:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rastro.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rastro/security/rastro-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Product Data
- Catalog Management
- Data Enrichment
- Artificial Intelligence
- Product Information Management
- E-Commerce
- MCP
---
