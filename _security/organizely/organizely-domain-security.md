---
api_specs:
- filename: organizely-adjustment-reasons-api-openapi.yml
  format: yaml
  label: Organizely Adjustment Reasons API
  slug: organizely-adjustment-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-adjustment-reasons-api-openapi.yml
- filename: organizely-bills-of-materials-api-openapi.yml
  format: yaml
  label: Organizely Bills of Materials API
  slug: organizely-bills-of-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-bills-of-materials-api-openapi.yml
- filename: organizely-custom-field-definitions-api-openapi.yml
  format: yaml
  label: Organizely Custom Field Definitions API
  slug: organizely-custom-field-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-custom-field-definitions-api-openapi.yml
- filename: organizely-inventory-adjustments-api-openapi.yml
  format: yaml
  label: Organizely Inventory Adjustments API
  slug: organizely-inventory-adjustments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-inventory-adjustments-api-openapi.yml
- filename: organizely-inventory-bins-api-openapi.yml
  format: yaml
  label: Organizely Inventory Bins API
  slug: organizely-inventory-bins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-inventory-bins-api-openapi.yml
- filename: organizely-inventory-levels-api-openapi.yml
  format: yaml
  label: Organizely Inventory Levels API
  slug: organizely-inventory-levels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-inventory-levels-api-openapi.yml
- filename: organizely-inventory-lots-api-openapi.yml
  format: yaml
  label: Organizely Inventory Lots API
  slug: organizely-inventory-lots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-inventory-lots-api-openapi.yml
- filename: organizely-lots-api-openapi.yml
  format: yaml
  label: Organizely Lots API
  slug: organizely-lots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-lots-api-openapi.yml
- filename: organizely-production-batches-api-openapi.yml
  format: yaml
  label: Organizely Production Batches API
  slug: organizely-production-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-production-batches-api-openapi.yml
- filename: organizely-products-api-openapi.yml
  format: yaml
  label: Organizely Products API
  slug: organizely-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-products-api-openapi.yml
- filename: organizely-purchase-orders-api-openapi.yml
  format: yaml
  label: Organizely Purchase Orders API
  slug: organizely-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-purchase-orders-api-openapi.yml
- filename: organizely-sales-channels-api-openapi.yml
  format: yaml
  label: Organizely Sales Channels API
  slug: organizely-sales-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-sales-channels-api-openapi.yml
- filename: organizely-store-locations-api-openapi.yml
  format: yaml
  label: Organizely Store Locations API
  slug: organizely-store-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-store-locations-api-openapi.yml
- filename: organizely-suppliers-api-openapi.yml
  format: yaml
  label: Organizely Suppliers API
  slug: organizely-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-suppliers-api-openapi.yml
- filename: organizely-variant-suppliers-api-openapi.yml
  format: yaml
  label: Organizely Variant Suppliers API
  slug: organizely-variant-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-variant-suppliers-api-openapi.yml
- filename: organizely-variants-api-openapi.yml
  format: yaml
  label: Organizely Variants API
  slug: organizely-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-variants-api-openapi.yml
- filename: organizely-work-orders-api-openapi.yml
  format: yaml
  label: Organizely Work Orders API
  slug: organizely-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/organizely/openapi/organizely-work-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: organizely.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 01:24:45 2027 GMT
  host: organizely.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Organizely Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Organizely, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Organizely
provider_slug: organizely
slug: organizely-domain-security
source_filename: organizely-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: organizely.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 01:24:45 2027 GMT\n  hsts: false\ndomains:\n- domain: organizely.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/organizely/security/organizely-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Manufacturing
- Inventory
- Purchasing
- ERP
- Shopify
- MCP
- Business Intelligence
---
