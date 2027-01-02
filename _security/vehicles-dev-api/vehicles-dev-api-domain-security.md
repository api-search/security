---
api_specs:
- filename: vehicles-dev-api-vehicles-api-openapi.yml
  format: yaml
  label: Vehicles.dev Vehicles API
  slug: vehicles-dev-api-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vehicles-dev-api/openapi/vehicles-dev-api-vehicles-api-openapi.yml
- filename: vehicles-dev-api-control-api-openapi.yml
  format: yaml
  label: Vehicles.dev Control API
  slug: vehicles-dev-api-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vehicles-dev-api/openapi/vehicles-dev-api-control-api-openapi.yml
- filename: vehicles-dev-api-operations-api-openapi.yml
  format: yaml
  label: Vehicles.dev Operations API
  slug: vehicles-dev-api-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vehicles-dev-api/openapi/vehicles-dev-api-operations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: vehicles.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 12 22:48:03 2027 GMT
  host: vehicles.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 22:47:54 2027 GMT
  host: api.vehicles.dev
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vehicles.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vehicles.dev, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Vehicles.dev
provider_slug: vehicles-dev-api
slug: vehicles-dev-api-domain-security
source_filename: vehicles-dev-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vehicles.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 22:48:03 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.vehicles.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 22:47:54 2027 GMT\n  hsts: null\ndomains:\n- domain: vehicles.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vehicles-dev-api/security/vehicles-dev-api-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Automotive
- Vehicle Data
- VIN Decoding
- Vehicle Valuation
- Market Value
- Vehicle Listings
- Recalls
- NHTSA
- vPIC
- Vehicle Specifications
- Depreciation
- Ownership Costs
- REST
- OpenAPI
- Vehicle Safety
- Car Listings
- Marketplace
- Pricing
- Cost of Ownership
- Vehicle Images
- MCP
- Agent Tools
- Machine Learning
- Price History
- Vehicle History Reports
---
