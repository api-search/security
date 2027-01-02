---
api_specs:
- filename: despegar-availability-api-openapi.yml
  format: yaml
  label: Despegar Availability API
  slug: despegar-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-availability-api-openapi.yml
- filename: despegar-booking-api-openapi.yml
  format: yaml
  label: Despegar Booking API
  slug: despegar-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-booking-api-openapi.yml
- filename: despegar-cancellations-api-openapi.yml
  format: yaml
  label: Despegar Cancellations API
  slug: despegar-cancellations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-cancellations-api-openapi.yml
- filename: despegar-changes-api-openapi.yml
  format: yaml
  label: Despegar Changes API
  slug: despegar-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-changes-api-openapi.yml
- filename: despegar-commission-update-api-openapi.yml
  format: yaml
  label: Despegar Commission Update API
  slug: despegar-commission-update-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-commission-update-api-openapi.yml
- filename: despegar-discovery-api-openapi.yml
  format: yaml
  label: Despegar Discovery API
  slug: despegar-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-discovery-api-openapi.yml
- filename: despegar-flights-api-openapi.yml
  format: yaml
  label: Despegar Flights API
  slug: despegar-flights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-flights-api-openapi.yml
- filename: despegar-geography-api-openapi.yml
  format: yaml
  label: Despegar Geography API
  slug: despegar-geography-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-geography-api-openapi.yml
- filename: despegar-hotel-api-openapi.yml
  format: yaml
  label: Despegar Hotel API
  slug: despegar-hotel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-hotel-api-openapi.yml
- filename: despegar-hotel-content-api-openapi.yml
  format: yaml
  label: Despegar Hotel content API
  slug: despegar-hotel-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-hotel-content-api-openapi.yml
- filename: despegar-hotels-inventory-api-openapi.yml
  format: yaml
  label: Despegar Hotels inventory API
  slug: despegar-hotels-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-hotels-inventory-api-openapi.yml
- filename: despegar-modalities-api-openapi.yml
  format: yaml
  label: Despegar Modalities API
  slug: despegar-modalities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-modalities-api-openapi.yml
- filename: despegar-payments-api-openapi.yml
  format: yaml
  label: Despegar Payments API
  slug: despegar-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-payments-api-openapi.yml
- filename: despegar-pre-booking-api-openapi.yml
  format: yaml
  label: Despegar Pre-booking API
  slug: despegar-pre-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-pre-booking-api-openapi.yml
- filename: despegar-price-jump-api-openapi.yml
  format: yaml
  label: Despegar Price Jump API
  slug: despegar-price-jump-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-price-jump-api-openapi.yml
- filename: despegar-reschedulings-api-openapi.yml
  format: yaml
  label: Despegar Reschedulings API
  slug: despegar-reschedulings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-reschedulings-api-openapi.yml
- filename: despegar-reservations-api-openapi.yml
  format: yaml
  label: Despegar Reservations API
  slug: despegar-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-reservations-api-openapi.yml
- filename: despegar-special-requests-api-openapi.yml
  format: yaml
  label: Despegar Special Requests API
  slug: despegar-special-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-special-requests-api-openapi.yml
- filename: despegar-suggestions-api-openapi.yml
  format: yaml
  label: Despegar Suggestions API
  slug: despegar-suggestions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-suggestions-api-openapi.yml
- filename: despegar-hotel-availability-api-openapi.yml
  format: yaml
  label: Despegar Hotel Availability API
  slug: despegar-hotel-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/despegar/openapi/despegar-hotel-availability-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: despegar.com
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
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 17 17:09:07 2027 GMT
  host: www.despegar.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 01:44:26 2027 GMT
  host: api-docs.despegar.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 17 17:09:07 2027 GMT
  host: api.despegar.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Despegar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Despegar, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Despegar
provider_slug: despegar
slug: despegar-domain-security
source_filename: despegar-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.despegar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:09:07 2027 GMT\n  hsts: null\n- host: api-docs.despegar.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 01:44:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.despegar.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 17:09:07 2027 GMT\n  hsts: false\ndomains:\n- domain: despegar.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/despegar/security/despegar-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Consumer
- Travel
- Hotels
- Flights
- Booking
- Tourism
- Latin America
- B2B
- MCP
---
