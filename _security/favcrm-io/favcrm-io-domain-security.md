---
api_specs:
- filename: favcrm-io-content-api-openapi.yml
  format: yaml
  label: FavCRM Content API
  slug: favcrm-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/favcrm-io/openapi/favcrm-io-content-api-openapi.yml
- filename: favcrm-io-events-api-openapi.yml
  format: yaml
  label: FavCRM Events API
  slug: favcrm-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/favcrm-io/openapi/favcrm-io-events-api-openapi.yml
- filename: favcrm-io-forms-and-surveys-api-openapi.yml
  format: yaml
  label: FavCRM Forms and Surveys API
  slug: favcrm-io-forms-and-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/favcrm-io/openapi/favcrm-io-forms-and-surveys-api-openapi.yml
- filename: favcrm-io-loyalty-and-offers-api-openapi.yml
  format: yaml
  label: FavCRM Loyalty and Offers API
  slug: favcrm-io-loyalty-and-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/favcrm-io/openapi/favcrm-io-loyalty-and-offers-api-openapi.yml
- filename: favcrm-io-member-session-api-openapi.yml
  format: yaml
  label: FavCRM Member Session API
  slug: favcrm-io-member-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/favcrm-io/openapi/favcrm-io-member-session-api-openapi.yml
- filename: favcrm-io-service-booking-api-openapi.yml
  format: yaml
  label: FavCRM Service Booking API
  slug: favcrm-io-service-booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/favcrm-io/openapi/favcrm-io-service-booking-api-openapi.yml
- filename: favcrm-io-shop-api-openapi.yml
  format: yaml
  label: FavCRM Shop API
  slug: favcrm-io-shop-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/favcrm-io/openapi/favcrm-io-shop-api-openapi.yml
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
  domain: favcrm.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 15:20:45 2027 GMT
  host: favcrm.io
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
- cert_expires: Feb 12 05:34:35 2027 GMT
  host: docs.favcrm.io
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
- cert_expires: Mar  7 02:59:28 2027 GMT
  host: api.favcrm.io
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
name: FavCRM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FavCRM, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FavCRM
provider_slug: favcrm-io
slug: favcrm-io-domain-security
source_filename: favcrm-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: favcrm.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 15:20:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.favcrm.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 05:34:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.favcrm.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 02:59:28 2027 GMT\n  hsts: null\ndomains:\n- domain: favcrm.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/favcrm-io/security/favcrm-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- CRM
- Appointment
- Membership
- WhatsApp
- Artificial Intelligence
---
