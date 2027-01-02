---
api_specs:
- filename: tripcom-searchattractionandactivity-api-openapi.yml
  format: yaml
  label: Trip.com SearchAttractionAndActivity API
  slug: tripcom-searchattractionandactivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripcom/openapi/tripcom-searchattractionandactivity-api-openapi.yml
- filename: tripcom-searchcars-api-openapi.yml
  format: yaml
  label: Trip.com SearchCars API
  slug: tripcom-searchcars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripcom/openapi/tripcom-searchcars-api-openapi.yml
- filename: tripcom-searchflightticket-api-openapi.yml
  format: yaml
  label: Trip.com SearchFlightTicket API
  slug: tripcom-searchflightticket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripcom/openapi/tripcom-searchflightticket-api-openapi.yml
- filename: tripcom-searchhotel-api-openapi.yml
  format: yaml
  label: Trip.com SearchHotel API
  slug: tripcom-searchhotel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tripcom/openapi/tripcom-searchhotel-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trip.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - globalsign
  - google
hosts:
- cert_expires: Apr  3 23:59:59 2027 GMT
  host: www.trip.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trip.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trip.com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Trip.com
provider_slug: tripcom
slug: tripcom-domain-security
source_filename: tripcom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trip.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: trip.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - globalsign\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tripcom/security/tripcom-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Travel
- Hotels
- Flights
- Car Rental
- Attractions
- Trains
- Booking
- Itinerary
- AI Plugin
---
