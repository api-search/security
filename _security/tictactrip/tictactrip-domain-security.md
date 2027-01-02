---
api_specs:
- filename: tictactrip-autocomplete-api-openapi.yml
  format: yaml
  label: TicTacTrip Autocomplete API
  slug: tictactrip-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tictactrip/openapi/tictactrip-autocomplete-api-openapi.yml
- filename: tictactrip-booking-api-openapi.yml
  format: yaml
  label: TicTacTrip Booking API
  slug: tictactrip-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tictactrip/openapi/tictactrip-booking-api-openapi.yml
- filename: tictactrip-cities-api-openapi.yml
  format: yaml
  label: TicTacTrip Cities API
  slug: tictactrip-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tictactrip/openapi/tictactrip-cities-api-openapi.yml
- filename: tictactrip-results-api-openapi.yml
  format: yaml
  label: TicTacTrip Results API
  slug: tictactrip-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tictactrip/openapi/tictactrip-results-api-openapi.yml
- filename: tictactrip-segmentproviders-api-openapi.yml
  format: yaml
  label: TicTacTrip SegmentProviders API
  slug: tictactrip-segmentproviders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tictactrip/openapi/tictactrip-segmentproviders-api-openapi.yml
- filename: tictactrip-stopclusters-api-openapi.yml
  format: yaml
  label: TicTacTrip StopClusters API
  slug: tictactrip-stopclusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tictactrip/openapi/tictactrip-stopclusters-api-openapi.yml
- filename: tictactrip-stopgroups-api-openapi.yml
  format: yaml
  label: TicTacTrip StopGroups API
  slug: tictactrip-stopgroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tictactrip/openapi/tictactrip-stopgroups-api-openapi.yml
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
  domain: tictactrip.eu
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 16:28:33 2027 GMT
  host: tictactrip.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 11:38:27 2027 GMT
  host: developers.tictactrip.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 07:42:05 2027 GMT
  host: api.tictactrip.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TicTacTrip Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TicTacTrip, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: TicTacTrip
provider_slug: tictactrip
slug: tictactrip-domain-security
source_filename: tictactrip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tictactrip.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 16:28:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.tictactrip.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 11:38:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.tictactrip.eu\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 07:42:05 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tictactrip.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/tictactrip/security/tictactrip-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Travel
- Transportation
- Trains
- Bus
- Booking
- Mobility
- Multi-Modal
- Ticketing
---
