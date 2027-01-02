---
api_specs:
- filename: deliverart-addresses-api-openapi.yml
  format: yaml
  label: Deliverart Addresses API
  slug: deliverart-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-addresses-api-openapi.yml
- filename: deliverart-companies-api-openapi.yml
  format: yaml
  label: Deliverart Companies API
  slug: deliverart-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-companies-api-openapi.yml
- filename: deliverart-customer-addresses-api-openapi.yml
  format: yaml
  label: Deliverart Customer addresses API
  slug: deliverart-customer-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-customer-addresses-api-openapi.yml
- filename: deliverart-customer-business-profiles-api-openapi.yml
  format: yaml
  label: Deliverart Customer business profiles API
  slug: deliverart-customer-business-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-customer-business-profiles-api-openapi.yml
- filename: deliverart-customers-api-openapi.yml
  format: yaml
  label: Deliverart Customers API
  slug: deliverart-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-customers-api-openapi.yml
- filename: deliverart-deliveries-api-openapi.yml
  format: yaml
  label: Deliverart Deliveries API
  slug: deliverart-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-deliveries-api-openapi.yml
- filename: deliverart-delivery-fee-api-openapi.yml
  format: yaml
  label: Deliverart Delivery fee API
  slug: deliverart-delivery-fee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-delivery-fee-api-openapi.yml
- filename: deliverart-me-api-openapi.yml
  format: yaml
  label: Deliverart Me API
  slug: deliverart-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-me-api-openapi.yml
- filename: deliverart-menu-api-openapi.yml
  format: yaml
  label: Deliverart Menu API
  slug: deliverart-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-menu-api-openapi.yml
- filename: deliverart-orders-api-openapi.yml
  format: yaml
  label: Deliverart Orders API
  slug: deliverart-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-orders-api-openapi.yml
- filename: deliverart-password-reset-api-openapi.yml
  format: yaml
  label: Deliverart Password reset API
  slug: deliverart-password-reset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-password-reset-api-openapi.yml
- filename: deliverart-points-of-sale-api-openapi.yml
  format: yaml
  label: Deliverart Points of sale API
  slug: deliverart-points-of-sale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-points-of-sale-api-openapi.yml
- filename: deliverart-registration-api-openapi.yml
  format: yaml
  label: Deliverart Registration API
  slug: deliverart-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-registration-api-openapi.yml
- filename: deliverart-reservation-api-openapi.yml
  format: yaml
  label: Deliverart Reservation API
  slug: deliverart-reservation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-reservation-api-openapi.yml
- filename: deliverart-take-away-api-openapi.yml
  format: yaml
  label: Deliverart Take away API
  slug: deliverart-take-away-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-take-away-api-openapi.yml
- filename: deliverart-work-shifts-api-openapi.yml
  format: yaml
  label: Deliverart Work Shifts API
  slug: deliverart-work-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deliverart/openapi/deliverart-work-shifts-api-openapi.yml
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
  domain: deliverart.it
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar  1 22:43:48 2027 GMT
  host: www.deliverart.it
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  7 23:59:59 2027 GMT
  host: apidoc.deliverart.it
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 23:59:59 2027 GMT
  host: pubapi.deliverart.it
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Deliverart Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deliverart, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Deliverart
provider_slug: deliverart
slug: deliverart-domain-security
source_filename: deliverart-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.deliverart.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 22:43:48 2027 GMT\n  hsts: false\n- host: apidoc.deliverart.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: false\n- host: pubapi.deliverart.it\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: deliverart.it\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deliverart/security/deliverart-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Food Delivery
- Restaurant
- Order Management
- Logistics
- Delivery
- Menu Management
- Point-of-Sale
---
