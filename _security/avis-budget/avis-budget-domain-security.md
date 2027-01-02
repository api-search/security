---
api_specs:
- filename: avis-budget-car-availability-api-openapi.yml
  format: yaml
  label: Avis Budget Group Car Availability API
  slug: avis-budget-car-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avis-budget/openapi/avis-budget-car-availability-api-openapi.yml
- filename: avis-budget-car-locations-api-openapi.yml
  format: yaml
  label: Avis Budget Group Car Locations API
  slug: avis-budget-car-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avis-budget/openapi/avis-budget-car-locations-api-openapi.yml
- filename: avis-budget-car-reservation-api-openapi.yml
  format: yaml
  label: Avis Budget Group Car Reservation API
  slug: avis-budget-car-reservation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avis-budget/openapi/avis-budget-car-reservation-api-openapi.yml
- filename: avis-budget-terms-and-conditions-api-openapi.yml
  format: yaml
  label: Avis Budget Group Terms And Conditions API
  slug: avis-budget-terms-and-conditions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avis-budget/openapi/avis-budget-terms-and-conditions-api-openapi.yml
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
  domain: avisbudgetgroup.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: avis.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: www.avisbudgetgroup.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 30 23:59:59 2027 GMT
  host: developer.avis.com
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
- cert_expires: Jun  4 23:59:59 2027 GMT
  host: stage.abgapiservices.com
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
name: Avis Budget Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Avis Budget Group, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Avis Budget Group
provider_slug: avis-budget
slug: avis-budget-domain-security
source_filename: avis-budget-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.avisbudgetgroup.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: developer.avis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: stage.abgapiservices.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  4 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: avisbudgetgroup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\
  \ []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: avis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/avis-budget/security/avis-budget-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fortune 500
- Car Rental
- Travel
- Mobility
- Fleet Management
- Transportation
- Reservations
- Vehicle Rental
- Partner API
- Hospitality
---
