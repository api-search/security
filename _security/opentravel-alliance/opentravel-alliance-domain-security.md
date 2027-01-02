---
api_specs:
- filename: opentravel-alliance-facilities-api-openapi.yml
  format: yaml
  label: OpenTravel Alliance Facilities API
  slug: opentravel-alliance-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentravel-alliance/openapi/opentravel-alliance-facilities-api-openapi.yml
- filename: opentravel-alliance-hospitalityfindhospitalityavailability-api-openapi.yml
  format: yaml
  label: OpenTravel Alliance Hospitality Find Hospitality Availability API
  slug: opentravel-alliance-hospitalityfindhospitalityavailability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentravel-alliance/openapi/opentravel-alliance-hospitalityfindhospitalityavailability-api-openapi.yml
- filename: opentravel-alliance-hospitalityoffers-api-openapi.yml
  format: yaml
  label: OpenTravel Alliance Hospitality Offers API
  slug: opentravel-alliance-hospitalityoffers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentravel-alliance/openapi/opentravel-alliance-hospitalityoffers-api-openapi.yml
- filename: opentravel-alliance-hospitalitypropertyoffers-api-openapi.yml
  format: yaml
  label: OpenTravel Alliance Hospitality Property Offers API
  slug: opentravel-alliance-hospitalitypropertyoffers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentravel-alliance/openapi/opentravel-alliance-hospitalitypropertyoffers-api-openapi.yml
- filename: opentravel-alliance-hospitalityretrievefacilityavailability-api-openapi.yml
  format: yaml
  label: OpenTravel Alliance Hospitality Retrieve Facility Availability API
  slug: opentravel-alliance-hospitalityretrievefacilityavailability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentravel-alliance/openapi/opentravel-alliance-hospitalityretrievefacilityavailability-api-openapi.yml
- filename: opentravel-alliance-hoteldescriptivecontents-api-openapi.yml
  format: yaml
  label: OpenTravel Alliance Hotel Descriptive Contents API
  slug: opentravel-alliance-hoteldescriptivecontents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentravel-alliance/openapi/opentravel-alliance-hoteldescriptivecontents-api-openapi.yml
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
  domain: opentravel.org
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 21:25:57 2027 GMT
  host: opentravel.org
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: 127.0.0.1
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenTravel Alliance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenTravel Alliance, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: OpenTravel Alliance
provider_slug: opentravel-alliance
slug: opentravel-alliance-domain-security
source_filename: opentravel-alliance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: opentravel.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 21:25:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: 127.0.0.1\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: opentravel.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/opentravel-alliance/security/opentravel-alliance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- United States
- Standards
- Aviation
- Hospitality
- Hotels
- Car Rental
- Rail
- Cruise
- Distribution
- GDS
- Booking
- Channels
- XML
- JSON Schema
---
