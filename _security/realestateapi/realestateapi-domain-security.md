---
api_specs:
- filename: realestateapi-avm-api-openapi.yml
  format: yaml
  label: RealEstateAPI AVM API
  slug: realestateapi-avm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realestateapi/openapi/realestateapi-avm-api-openapi.yml
- filename: realestateapi-comparables-api-openapi.yml
  format: yaml
  label: RealEstateAPI Comparables API
  slug: realestateapi-comparables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realestateapi/openapi/realestateapi-comparables-api-openapi.yml
- filename: realestateapi-liens-api-openapi.yml
  format: yaml
  label: RealEstateAPI Liens API
  slug: realestateapi-liens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realestateapi/openapi/realestateapi-liens-api-openapi.yml
- filename: realestateapi-mls-api-openapi.yml
  format: yaml
  label: RealEstateAPI MLS API
  slug: realestateapi-mls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realestateapi/openapi/realestateapi-mls-api-openapi.yml
- filename: realestateapi-parcel-api-openapi.yml
  format: yaml
  label: RealEstateAPI Parcel API
  slug: realestateapi-parcel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realestateapi/openapi/realestateapi-parcel-api-openapi.yml
- filename: realestateapi-property-detail-api-openapi.yml
  format: yaml
  label: RealEstateAPI Property Detail API
  slug: realestateapi-property-detail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realestateapi/openapi/realestateapi-property-detail-api-openapi.yml
- filename: realestateapi-property-search-api-openapi.yml
  format: yaml
  label: RealEstateAPI Property Search API
  slug: realestateapi-property-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realestateapi/openapi/realestateapi-property-search-api-openapi.yml
- filename: realestateapi-skip-trace-api-openapi.yml
  format: yaml
  label: RealEstateAPI Skip Trace API
  slug: realestateapi-skip-trace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/realestateapi/openapi/realestateapi-skip-trace-api-openapi.yml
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
  domain: realestateapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Jan 19 13:20:06 2027 GMT
  host: www.realestateapi.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 01:03:15 2027 GMT
  host: api.realestateapi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: RealEstateAPI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RealEstateAPI, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RealEstateAPI
provider_slug: realestateapi
slug: realestateapi-domain-security
source_filename: realestateapi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.realestateapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 13:20:06 2027 GMT\n  hsts: null\n- host: api.realestateapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 01:03:15 2027 GMT\n  hsts: false\ndomains:\n- domain: realestateapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/realestateapi/security/realestateapi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Real Estate
- Property Data
- MLS
- Valuation
- Geospatial
- Skip Tracing
- PropTech
---
