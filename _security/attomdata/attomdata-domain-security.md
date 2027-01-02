---
api_specs:
- filename: attomdata-all-events-api-openapi.yml
  format: yaml
  label: ATTOM All Events API
  slug: attomdata-all-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-all-events-api-openapi.yml
- filename: attomdata-assessment-api-openapi.yml
  format: yaml
  label: ATTOM Assessment API
  slug: attomdata-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-assessment-api-openapi.yml
- filename: attomdata-avm-api-openapi.yml
  format: yaml
  label: ATTOM AVM API
  slug: attomdata-avm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-avm-api-openapi.yml
- filename: attomdata-boundary-api-openapi.yml
  format: yaml
  label: ATTOM Boundary API
  slug: attomdata-boundary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-boundary-api-openapi.yml
- filename: attomdata-building-permits-api-openapi.yml
  format: yaml
  label: ATTOM Building Permits API
  slug: attomdata-building-permits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-building-permits-api-openapi.yml
- filename: attomdata-community-api-openapi.yml
  format: yaml
  label: ATTOM Community API
  slug: attomdata-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-community-api-openapi.yml
- filename: attomdata-hierarchy-api-openapi.yml
  format: yaml
  label: ATTOM Hierarchy API
  slug: attomdata-hierarchy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-hierarchy-api-openapi.yml
- filename: attomdata-home-equity-api-openapi.yml
  format: yaml
  label: ATTOM Home Equity API
  slug: attomdata-home-equity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-home-equity-api-openapi.yml
- filename: attomdata-location-api-openapi.yml
  format: yaml
  label: ATTOM Location API
  slug: attomdata-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-location-api-openapi.yml
- filename: attomdata-lookup-api-openapi.yml
  format: yaml
  label: ATTOM Lookup API
  slug: attomdata-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-lookup-api-openapi.yml
- filename: attomdata-parcel-tiles-api-openapi.yml
  format: yaml
  label: ATTOM Parcel Tiles API
  slug: attomdata-parcel-tiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-parcel-tiles-api-openapi.yml
- filename: attomdata-poi-categories-api-openapi.yml
  format: yaml
  label: ATTOM POI Categories API
  slug: attomdata-poi-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-poi-categories-api-openapi.yml
- filename: attomdata-poi-search-api-openapi.yml
  format: yaml
  label: ATTOM POI Search API
  slug: attomdata-poi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-poi-search-api-openapi.yml
- filename: attomdata-pre-foreclosure-api-openapi.yml
  format: yaml
  label: ATTOM Pre-Foreclosure API
  slug: attomdata-pre-foreclosure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-pre-foreclosure-api-openapi.yml
- filename: attomdata-property-api-openapi.yml
  format: yaml
  label: ATTOM Property API
  slug: attomdata-property-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-property-api-openapi.yml
- filename: attomdata-sale-api-openapi.yml
  format: yaml
  label: ATTOM Sale API
  slug: attomdata-sale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-sale-api-openapi.yml
- filename: attomdata-sales-trends-api-openapi.yml
  format: yaml
  label: ATTOM Sales Trends API
  slug: attomdata-sales-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-sales-trends-api-openapi.yml
- filename: attomdata-school-api-openapi.yml
  format: yaml
  label: ATTOM School API
  slug: attomdata-school-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attomdata/openapi/attomdata-school-api-openapi.yml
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
  domain: attomdata.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Mar 24 23:59:59 2027 GMT
  host: www.attomdata.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  4 23:59:59 2027 GMT
  host: api.developer.attomdata.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: api.gateway.attomdata.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ATTOM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ATTOM, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ATTOM
provider_slug: attomdata
slug: attomdata-domain-security
source_filename: attomdata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.attomdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.developer.attomdata.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.gateway.attomdata.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: attomdata.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt:\
  \ true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/attomdata/security/attomdata-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Real Estate
- Property Data
- Property Intelligence
- Mortgage
- AVM
- Foreclosure
- Transaction
- Owner Data
- Building Permits
- Geospatial
- Boundaries
- Demographics
- Neighborhood
- POI
- Insurance
- PropTech
---
