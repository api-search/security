---
api_specs:
- filename: gingr-invoices-api-openapi.yml
  format: yaml
  label: Gingr Invoices API
  slug: gingr-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-invoices-api-openapi.yml
- filename: gingr-payments-api-openapi.yml
  format: yaml
  label: Gingr Payments API
  slug: gingr-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-payments-api-openapi.yml
- filename: gingr-pets-api-openapi.yml
  format: yaml
  label: Gingr Pets API
  slug: gingr-pets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-pets-api-openapi.yml
- filename: gingr-booking-type-rates-api-openapi.yml
  format: yaml
  label: Gingr Booking Type Rates API
  slug: gingr-booking-type-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-booking-type-rates-api-openapi.yml
- filename: gingr-bookings-api-openapi.yml
  format: yaml
  label: Gingr Bookings API
  slug: gingr-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-bookings-api-openapi.yml
- filename: gingr-card-on-file-api-openapi.yml
  format: yaml
  label: Gingr Card On File API
  slug: gingr-card-on-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-card-on-file-api-openapi.yml
- filename: gingr-config-api-openapi.yml
  format: yaml
  label: Gingr Config API
  slug: gingr-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-config-api-openapi.yml
- filename: gingr-group-classes-api-openapi.yml
  format: yaml
  label: Gingr Group Classes API
  slug: gingr-group-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-group-classes-api-openapi.yml
- filename: gingr-parents-api-openapi.yml
  format: yaml
  label: Gingr Parents API
  slug: gingr-parents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-parents-api-openapi.yml
- filename: gingr-payment-api-openapi.yml
  format: yaml
  label: Gingr Payment API
  slug: gingr-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-payment-api-openapi.yml
- filename: gingr-precheck-api-openapi.yml
  format: yaml
  label: Gingr Precheck API
  slug: gingr-precheck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-precheck-api-openapi.yml
- filename: gingr-upload-api-openapi.yml
  format: yaml
  label: Gingr Upload API
  slug: gingr-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gingr/openapi/gingr-upload-api-openapi.yml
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
  domain: gingrapp.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - atlassian
  - google
  - microsoft
  - openai
  - postman
  - stripe
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gingr.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
hosts:
- cert_expires: Feb 10 19:00:43 2027 GMT
  host: www.gingrapp.com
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
- cert_expires: Jan 18 23:43:21 2027 GMT
  host: support.gingrapp.com
  hsts: true
  hsts_max_age: 259200
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 10 23:59:59 2027 GMT
  host: api.gingr.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gingr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gingr, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gingr
provider_slug: gingr
slug: gingr-domain-security
source_filename: gingr-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.gingrapp.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 19:00:43 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: support.gingrapp.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 23:43:21 2027 GMT\n  hsts: true\n  hsts_max_age: 259200\n- host: api.gingr.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: gingrapp.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  - postman\n  - stripe\n  mx: 1\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gingr.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gingr/security/gingr-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Pet Care
- Pet Daycare
- Boarding
- Grooming
- Vertical SaaS
- Scheduling
- Payments
---
