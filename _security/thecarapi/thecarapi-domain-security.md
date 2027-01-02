---
api_specs:
- filename: thecarapi-auctions-history-api-openapi.yml
  format: yaml
  label: TheCarApi Auctions & history API
  slug: thecarapi-auctions-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecarapi/openapi/thecarapi-auctions-history-api-openapi.yml
- filename: thecarapi-catalog-api-openapi.yml
  format: yaml
  label: TheCarApi Catalog API
  slug: thecarapi-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecarapi/openapi/thecarapi-catalog-api-openapi.yml
- filename: thecarapi-european-classifieds-api-openapi.yml
  format: yaml
  label: TheCarApi European classifieds API
  slug: thecarapi-european-classifieds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecarapi/openapi/thecarapi-european-classifieds-api-openapi.yml
- filename: thecarapi-filter-facets-api-openapi.yml
  format: yaml
  label: TheCarApi Filter facets API
  slug: thecarapi-filter-facets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecarapi/openapi/thecarapi-filter-facets-api-openapi.yml
- filename: thecarapi-health-contract-api-openapi.yml
  format: yaml
  label: TheCarApi Health & contract API
  slug: thecarapi-health-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecarapi/openapi/thecarapi-health-contract-api-openapi.yml
- filename: thecarapi-import-calculator-api-openapi.yml
  format: yaml
  label: TheCarApi Import calculator API
  slug: thecarapi-import-calculator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecarapi/openapi/thecarapi-import-calculator-api-openapi.yml
- filename: thecarapi-market-intelligence-api-openapi.yml
  format: yaml
  label: TheCarApi Market intelligence API
  slug: thecarapi-market-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecarapi/openapi/thecarapi-market-intelligence-api-openapi.yml
- filename: thecarapi-seo-helpers-api-openapi.yml
  format: yaml
  label: TheCarApi SEO helpers API
  slug: thecarapi-seo-helpers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecarapi/openapi/thecarapi-seo-helpers-api-openapi.yml
- filename: thecarapi-top-offers-api-openapi.yml
  format: yaml
  label: TheCarApi Top offers API
  slug: thecarapi-top-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecarapi/openapi/thecarapi-top-offers-api-openapi.yml
- filename: thecarapi-vehicle-details-api-openapi.yml
  format: yaml
  label: TheCarApi Vehicle details API
  slug: thecarapi-vehicle-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecarapi/openapi/thecarapi-vehicle-details-api-openapi.yml
- filename: thecarapi-search-and-discovery-api-openapi.yml
  format: yaml
  label: TheCarApi Search and Discovery API
  slug: thecarapi-search-and-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thecarapi/openapi/thecarapi-search-and-discovery-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: thecarapi.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  5 20:27:52 2027 GMT
  host: thecarapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  7 01:20:24 2027 GMT
  host: api.thecarapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: TheCarApi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TheCarApi, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: TheCarApi
provider_slug: thecarapi
slug: thecarapi-domain-security
source_filename: thecarapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: thecarapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 20:27:52 2027 GMT\n  hsts: false\n- host: api.thecarapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 01:20:24 2027 GMT\n  hsts: null\ndomains:\n- domain: thecarapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/thecarapi/security/thecarapi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automotive
- Vehicle Data
- Car Auctions
- Used Cars
- Vehicle Inventory
- Classifieds
- Market Intelligence
- Pricing
- VIN
- Image CDN
- Europe
- South Korea
- Japan Auctions
---
