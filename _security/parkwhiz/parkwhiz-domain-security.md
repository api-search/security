---
api_specs:
- filename: parkwhiz-accounts-vehicles-api-openapi.yml
  format: yaml
  label: ParkWhiz Accounts & Vehicles API
  slug: parkwhiz-accounts-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkwhiz/openapi/parkwhiz-accounts-vehicles-api-openapi.yml
- filename: parkwhiz-bookings-api-openapi.yml
  format: yaml
  label: ParkWhiz Bookings API
  slug: parkwhiz-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkwhiz/openapi/parkwhiz-bookings-api-openapi.yml
- filename: parkwhiz-monthly-parking-api-openapi.yml
  format: yaml
  label: ParkWhiz Monthly Parking API
  slug: parkwhiz-monthly-parking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkwhiz/openapi/parkwhiz-monthly-parking-api-openapi.yml
- filename: parkwhiz-quotes-locations-api-openapi.yml
  format: yaml
  label: ParkWhiz Quotes & Locations API
  slug: parkwhiz-quotes-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkwhiz/openapi/parkwhiz-quotes-locations-api-openapi.yml
- filename: parkwhiz-tickets-api-openapi.yml
  format: yaml
  label: ParkWhiz Tickets API
  slug: parkwhiz-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkwhiz/openapi/parkwhiz-tickets-api-openapi.yml
- filename: parkwhiz-venues-events-api-openapi.yml
  format: yaml
  label: ParkWhiz Venues & Events API
  slug: parkwhiz-venues-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkwhiz/openapi/parkwhiz-venues-events-api-openapi.yml
- filename: parkwhiz-oauth-api-openapi.yml
  format: yaml
  label: ParkWhiz O Auth API
  slug: parkwhiz-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parkwhiz/openapi/parkwhiz-oauth-api-openapi.yml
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
  domain: parkwhiz.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - apple
  - atlassian
  - facebook
  - google
hosts:
- cert_expires: Apr 19 23:59:59 2027 GMT
  host: www.parkwhiz.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  2 06:31:29 2027 GMT
  host: developer.parkwhiz.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 19 23:59:59 2027 GMT
  host: api.parkwhiz.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ParkWhiz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ParkWhiz, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ParkWhiz
provider_slug: parkwhiz
slug: parkwhiz-domain-security
source_filename: parkwhiz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.parkwhiz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.parkwhiz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 06:31:29 2027 GMT\n  hsts: false\n- host: api.parkwhiz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: parkwhiz.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - ahrefs\n  - apple\n  - atlassian\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/parkwhiz/security/parkwhiz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Parking
- Mobility
- Reservations
- Booking
- Transportation
- Location
- Event
---
