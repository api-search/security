---
api_specs:
- filename: quandoo-availabilities-api-openapi.yml
  format: yaml
  label: Quandoo Availabilities API
  slug: quandoo-availabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandoo/openapi/quandoo-availabilities-api-openapi.yml
- filename: quandoo-customers-api-openapi.yml
  format: yaml
  label: Quandoo Customers API
  slug: quandoo-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandoo/openapi/quandoo-customers-api-openapi.yml
- filename: quandoo-merchants-api-openapi.yml
  format: yaml
  label: Quandoo Merchants API
  slug: quandoo-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandoo/openapi/quandoo-merchants-api-openapi.yml
- filename: quandoo-reservation-enquiries-api-openapi.yml
  format: yaml
  label: Quandoo Reservation Enquiries API
  slug: quandoo-reservation-enquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandoo/openapi/quandoo-reservation-enquiries-api-openapi.yml
- filename: quandoo-reservation-settings-api-openapi.yml
  format: yaml
  label: Quandoo Reservation Settings API
  slug: quandoo-reservation-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandoo/openapi/quandoo-reservation-settings-api-openapi.yml
- filename: quandoo-reservations-api-openapi.yml
  format: yaml
  label: Quandoo Reservations API
  slug: quandoo-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandoo/openapi/quandoo-reservations-api-openapi.yml
- filename: quandoo-reservations-tags-api-openapi.yml
  format: yaml
  label: Quandoo Reservations Tags API
  slug: quandoo-reservations-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandoo/openapi/quandoo-reservations-tags-api-openapi.yml
- filename: quandoo-reviews-api-openapi.yml
  format: yaml
  label: Quandoo Reviews API
  slug: quandoo-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandoo/openapi/quandoo-reviews-api-openapi.yml
- filename: quandoo-status-api-openapi.yml
  format: yaml
  label: Quandoo Status API
  slug: quandoo-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandoo/openapi/quandoo-status-api-openapi.yml
- filename: quandoo-validations-api-openapi.yml
  format: yaml
  label: Quandoo Validations API
  slug: quandoo-validations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quandoo/openapi/quandoo-validations-api-openapi.yml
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
  domain: quandoo.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: www.quandoo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- host: docs.quandoo.com
  https: false
  https_record:
    present: false
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: public-api.prod.quandoo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Quandoo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quandoo, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Quandoo
provider_slug: quandoo
slug: quandoo-domain-security
source_filename: quandoo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quandoo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: null\n- host: docs.quandoo.com\n  https_record:\n    present: false\n  https: false\n- host: public-api.prod.quandoo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: quandoo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quandoo/security/quandoo-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Restaurant
- Reservations
- Booking
- Availability
- Merchants
- Marketplace
---
