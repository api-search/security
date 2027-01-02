---
api_specs:
- filename: inventory-data-gov-dataset-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Dataset API
  slug: inventory-data-gov-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-dataset-api-openapi.yml
- filename: inventory-data-gov-harvest-record-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Harvest Record API
  slug: inventory-data-gov-harvest-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-harvest-record-api-openapi.yml
- filename: inventory-data-gov-keywords-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Keywords API
  slug: inventory-data-gov-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-keywords-api-openapi.yml
- filename: inventory-data-gov-location-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Location API
  slug: inventory-data-gov-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-location-api-openapi.yml
- filename: inventory-data-gov-locations-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Locations API
  slug: inventory-data-gov-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-locations-api-openapi.yml
- filename: inventory-data-gov-organizations-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Organizations API
  slug: inventory-data-gov-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-organizations-api-openapi.yml
- filename: inventory-data-gov-publishers-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Publishers API
  slug: inventory-data-gov-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-publishers-api-openapi.yml
- filename: inventory-data-gov-search-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Search API
  slug: inventory-data-gov-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-search-api-openapi.yml
- filename: inventory-data-gov-stats-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Stats API
  slug: inventory-data-gov-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-stats-api-openapi.yml
- filename: inventory-data-gov-open-search-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Open Search API
  slug: inventory-data-gov-open-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-open-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: data.gov
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 21:21:06 2027 GMT
  host: inventory.data.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Data.gov Inventory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Data.gov Inventory, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Data.gov Inventory
provider_slug: inventory-data-gov
slug: inventory-data-gov-domain-security
source_filename: inventory-data-gov-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: inventory.data.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:21:06 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: data.gov\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inventory-data-gov/security/inventory-data-gov-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Open Data
- CKAN
- Data Catalog
- DCAT
- Government Data
- Federal Government
- United States
---
