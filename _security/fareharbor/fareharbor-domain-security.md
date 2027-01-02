---
api_specs:
- filename: fareharbor-availabilities-endpoints-api-openapi.yml
  format: yaml
  label: FareHarbor Availabilities Endpoints API
  slug: fareharbor-availabilities-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareharbor/openapi/fareharbor-availabilities-endpoints-api-openapi.yml
- filename: fareharbor-bookings-endpoints-api-openapi.yml
  format: yaml
  label: FareHarbor Bookings Endpoints API
  slug: fareharbor-bookings-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareharbor/openapi/fareharbor-bookings-endpoints-api-openapi.yml
- filename: fareharbor-checkin-endpoints-api-openapi.yml
  format: yaml
  label: FareHarbor Checkin Endpoints API
  slug: fareharbor-checkin-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareharbor/openapi/fareharbor-checkin-endpoints-api-openapi.yml
- filename: fareharbor-company-endpoints-api-openapi.yml
  format: yaml
  label: FareHarbor Company Endpoints API
  slug: fareharbor-company-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareharbor/openapi/fareharbor-company-endpoints-api-openapi.yml
- filename: fareharbor-crew-members-endpoints-api-openapi.yml
  format: yaml
  label: FareHarbor Crew Members Endpoints API
  slug: fareharbor-crew-members-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareharbor/openapi/fareharbor-crew-members-endpoints-api-openapi.yml
- filename: fareharbor-items-endpoints-api-openapi.yml
  format: yaml
  label: FareHarbor Items Endpoints API
  slug: fareharbor-items-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareharbor/openapi/fareharbor-items-endpoints-api-openapi.yml
- filename: fareharbor-lodging-endpoints-api-openapi.yml
  format: yaml
  label: FareHarbor Lodging Endpoints API
  slug: fareharbor-lodging-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareharbor/openapi/fareharbor-lodging-endpoints-api-openapi.yml
- filename: fareharbor-ping-api-openapi.yml
  format: yaml
  label: FareHarbor Ping API
  slug: fareharbor-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareharbor/openapi/fareharbor-ping-api-openapi.yml
- filename: fareharbor-roles-endpoints-api-openapi.yml
  format: yaml
  label: FareHarbor Roles Endpoints API
  slug: fareharbor-roles-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareharbor/openapi/fareharbor-roles-endpoints-api-openapi.yml
- filename: fareharbor-users-endpoints-api-openapi.yml
  format: yaml
  label: FareHarbor Users Endpoints API
  slug: fareharbor-users-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fareharbor/openapi/fareharbor-users-endpoints-api-openapi.yml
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
  domain: fareharbor.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: fareharbor.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 24 23:59:59 2027 GMT
  host: developer.fareharbor.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 27 23:59:59 2027 GMT
  host: demo.fareharbor.com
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
name: FareHarbor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FareHarbor, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: FareHarbor
provider_slug: fareharbor
slug: fareharbor-domain-security
source_filename: fareharbor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fareharbor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.fareharbor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: demo.fareharbor.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fareharbor.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi:\
  \ true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fareharbor/security/fareharbor-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Booking
- Software-as-a-Service
- Tourism
- Software
---
