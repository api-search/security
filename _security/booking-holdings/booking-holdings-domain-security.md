---
api_specs:
- filename: booking-holdings-accommodations-api-openapi.yml
  format: yaml
  label: Booking Holdings Accommodations API
  slug: booking-holdings-accommodations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-accommodations-api-openapi.yml
- filename: booking-holdings-attachments-api-openapi.yml
  format: yaml
  label: Booking Holdings Attachments API
  slug: booking-holdings-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-attachments-api-openapi.yml
- filename: booking-holdings-cars-api-openapi.yml
  format: yaml
  label: Booking Holdings Cars API
  slug: booking-holdings-cars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-cars-api-openapi.yml
- filename: booking-holdings-common-languages-api-openapi.yml
  format: yaml
  label: Booking Holdings Common/languages API
  slug: booking-holdings-common-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-common-languages-api-openapi.yml
- filename: booking-holdings-common-locations-api-openapi.yml
  format: yaml
  label: Booking Holdings Common/locations API
  slug: booking-holdings-common-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-common-locations-api-openapi.yml
- filename: booking-holdings-common-payments-api-openapi.yml
  format: yaml
  label: Booking Holdings Common/payments API
  slug: booking-holdings-common-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-common-payments-api-openapi.yml
- filename: booking-holdings-conversations-api-openapi.yml
  format: yaml
  label: Booking Holdings Conversations API
  slug: booking-holdings-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-conversations-api-openapi.yml
- filename: booking-holdings-messages-api-openapi.yml
  format: yaml
  label: Booking Holdings Messages API
  slug: booking-holdings-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-messages-api-openapi.yml
- filename: booking-holdings-orders-api-openapi.yml
  format: yaml
  label: Booking Holdings Orders API
  slug: booking-holdings-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-orders-api-openapi.yml
- filename: booking-holdings-connection-status-api-openapi.yml
  format: yaml
  label: Booking Holdings Connection status API
  slug: booking-holdings-connection-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-connection-status-api-openapi.yml
- filename: booking-holdings-connections-api-openapi.yml
  format: yaml
  label: Booking Holdings Connections API
  slug: booking-holdings-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-connections-api-openapi.yml
- filename: booking-holdings-disconnection-summaries-api-openapi.yml
  format: yaml
  label: Booking Holdings Disconnection summaries API
  slug: booking-holdings-disconnection-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-disconnection-summaries-api-openapi.yml
- filename: booking-holdings-requests-api-openapi.yml
  format: yaml
  label: Booking Holdings Requests API
  slug: booking-holdings-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/booking-holdings/openapi/booking-holdings-requests-api-openapi.yml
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
  domain: bookingholdings.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: booking.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - globalsign
  - google
  - microsoft
  - miro
  - openai
  - slack
hosts:
- cert_expires: Mar 26 23:59:59 2027 GMT
  host: www.bookingholdings.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 18 23:59:59 2027 GMT
  host: developers.booking.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: demandapi.booking.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Booking Holdings Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Booking Holdings, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Booking Holdings
provider_slug: booking-holdings
slug: booking-holdings-domain-security
source_filename: booking-holdings-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bookingholdings.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 26 23:59:59 2027 GMT\n  hsts: false\n- host: developers.booking.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:59:59 2027 GMT\n  hsts: false\n- host: demandapi.booking.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: bookingholdings.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n\
  \  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: booking.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  - openai\n  - slack\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/booking-holdings/security/booking-holdings-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Accommodation
- Airlines
- Car Rentals
- Hospitality
- Hotels
- Restaurant
- Travel
---
