---
api_specs:
- filename: turno-assignments-api-openapi.yml
  format: yaml
  label: Turno Assignments API
  slug: turno-assignments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-assignments-api-openapi.yml
- filename: turno-blocked-dates-api-openapi.yml
  format: yaml
  label: Turno Blocked Dates API
  slug: turno-blocked-dates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-blocked-dates-api-openapi.yml
- filename: turno-bookings-api-openapi.yml
  format: yaml
  label: Turno Bookings API
  slug: turno-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-bookings-api-openapi.yml
- filename: turno-checklists-api-openapi.yml
  format: yaml
  label: Turno Checklists API
  slug: turno-checklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-checklists-api-openapi.yml
- filename: turno-cleaners-api-openapi.yml
  format: yaml
  label: Turno Cleaners API
  slug: turno-cleaners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-cleaners-api-openapi.yml
- filename: turno-ext-1-0-api-openapi.yml
  format: yaml
  label: Turno Ext.1.0 API
  slug: turno-ext-1-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-ext-1-0-api-openapi.yml
- filename: turno-oauth-api-openapi.yml
  format: yaml
  label: Turno OAuth API
  slug: turno-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-oauth-api-openapi.yml
- filename: turno-problems-api-openapi.yml
  format: yaml
  label: Turno Problems API
  slug: turno-problems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-problems-api-openapi.yml
- filename: turno-projects-api-openapi.yml
  format: yaml
  label: Turno Projects API
  slug: turno-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-projects-api-openapi.yml
- filename: turno-properties-api-openapi.yml
  format: yaml
  label: Turno Properties API
  slug: turno-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-properties-api-openapi.yml
- filename: turno-reviews-api-openapi.yml
  format: yaml
  label: Turno Reviews API
  slug: turno-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-reviews-api-openapi.yml
- filename: turno-webhooks-api-openapi.yml
  format: yaml
  label: Turno Webhooks API
  slug: turno-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turno/openapi/turno-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2027-01-01'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: turno.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2027-01-01'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: turnoverbnb.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Feb 22 23:21:12 2027 GMT
  host: turno.com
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
- cert_expires: Feb 27 13:46:07 2027 GMT
  host: apidocs.turnoverbnb.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 23:24:40 2027 GMT
  host: api.turnoverbnb.com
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
name: Turno Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Turno, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Turno
provider_slug: turno
slug: turno-domain-security
source_filename: turno-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2027-01-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: turno.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:21:12 2027 GMT\n  hsts: null\n- host: apidocs.turnoverbnb.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 13:46:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.turnoverbnb.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:24:40 2027 GMT\n  hsts: null\ndomains:\n- domain: turno.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2027-01-01'\n    published: false\n- domain: turnoverbnb.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2027-01-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/turno/security/turno-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Short-Term Rental
- Vacation Rentals
- Cleaning
- Turnover Management
- Property Management
- Airbnb
---
