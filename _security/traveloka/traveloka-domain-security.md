---
api_specs:
- filename: traveloka-1-1-content-hotel-room-api-openapi.yml
  format: yaml
  label: Traveloka 1.1 Content - Hotel & Room API
  slug: traveloka-1-1-content-hotel-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-1-1-content-hotel-room-api-openapi.yml
- filename: traveloka-2-1-search-hotellist-api-openapi.yml
  format: yaml
  label: Traveloka 2.1 Search - HotelList API
  slug: traveloka-2-1-search-hotellist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-2-1-search-hotellist-api-openapi.yml
- filename: traveloka-2-2-search-roomlist-api-openapi.yml
  format: yaml
  label: Traveloka 2.2 Search - RoomList API
  slug: traveloka-2-2-search-roomlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-2-2-search-roomlist-api-openapi.yml
- filename: traveloka-2-3-search-bulkroomlist-api-openapi.yml
  format: yaml
  label: Traveloka 2.3 Search - BulkRoomList API
  slug: traveloka-2-3-search-bulkroomlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-2-3-search-bulkroomlist-api-openapi.yml
- filename: traveloka-3-1-booking-book-api-openapi.yml
  format: yaml
  label: Traveloka 3.1 Booking - Book API
  slug: traveloka-3-1-booking-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-3-1-booking-book-api-openapi.yml
- filename: traveloka-3-2-booking-issuecheck-api-openapi.yml
  format: yaml
  label: Traveloka 3.2 Booking - IssueCheck API
  slug: traveloka-3-2-booking-issuecheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-3-2-booking-issuecheck-api-openapi.yml
- filename: traveloka-3-3-booking-issue-api-openapi.yml
  format: yaml
  label: Traveloka 3.3 Booking - Issue API
  slug: traveloka-3-3-booking-issue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-3-3-booking-issue-api-openapi.yml
- filename: traveloka-3-4-booking-bookingsummary-api-openapi.yml
  format: yaml
  label: Traveloka 3.4 Booking - BookingSummary API
  slug: traveloka-3-4-booking-bookingsummary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-3-4-booking-bookingsummary-api-openapi.yml
- filename: traveloka-3-5-booking-cancel-api-openapi.yml
  format: yaml
  label: Traveloka 3.5 Booking - Cancel API
  slug: traveloka-3-5-booking-cancel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-3-5-booking-cancel-api-openapi.yml
- filename: traveloka-authorization-api-openapi.yml
  format: yaml
  label: Traveloka Authorization API
  slug: traveloka-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-authorization-api-openapi.yml
- filename: traveloka-booking-api-openapi.yml
  format: yaml
  label: Traveloka Booking API
  slug: traveloka-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-booking-api-openapi.yml
- filename: traveloka-content-api-openapi.yml
  format: yaml
  label: Traveloka Content API
  slug: traveloka-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-content-api-openapi.yml
- filename: traveloka-discovery-optional-api-openapi.yml
  format: yaml
  label: Traveloka Discovery (Optional) API
  slug: traveloka-discovery-optional-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-discovery-optional-api-openapi.yml
- filename: traveloka-rate-api-openapi.yml
  format: yaml
  label: Traveloka Rate API
  slug: traveloka-rate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traveloka/openapi/traveloka-rate-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: traveloka.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: www.traveloka.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May  4 23:59:59 2027 GMT
  host: developer.connect.traveloka.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 16 23:59:59 2027 GMT
  host: api.connect.traveloka.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Traveloka Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Traveloka, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Traveloka
provider_slug: traveloka
slug: traveloka-domain-security
source_filename: traveloka-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.traveloka.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: false\n- host: developer.connect.traveloka.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.connect.traveloka.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: traveloka.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n \
  \ mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/traveloka/security/traveloka-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Travel
- Online Travel Agency
- Accommodation
- Hotel Booking
- Flights
- Activities
- Hospitality
- Distribution
- Channel Manager
- Open Travel
- Southeast Asia
- Indonesia
- Hotels
---
