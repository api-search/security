---
api_specs:
- filename: fleetio-contacts-api-openapi.yml
  format: yaml
  label: Fleetio Contacts API
  slug: fleetio-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetio/openapi/fleetio-contacts-api-openapi.yml
- filename: fleetio-fuel-entries-api-openapi.yml
  format: yaml
  label: Fleetio Fuel Entries API
  slug: fleetio-fuel-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetio/openapi/fleetio-fuel-entries-api-openapi.yml
- filename: fleetio-inspections-api-openapi.yml
  format: yaml
  label: Fleetio Inspections API
  slug: fleetio-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetio/openapi/fleetio-inspections-api-openapi.yml
- filename: fleetio-inventory-journal-entries-api-openapi.yml
  format: yaml
  label: Fleetio Inventory Journal Entries API
  slug: fleetio-inventory-journal-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetio/openapi/fleetio-inventory-journal-entries-api-openapi.yml
- filename: fleetio-issues-api-openapi.yml
  format: yaml
  label: Fleetio Issues API
  slug: fleetio-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetio/openapi/fleetio-issues-api-openapi.yml
- filename: fleetio-parts-api-openapi.yml
  format: yaml
  label: Fleetio Parts API
  slug: fleetio-parts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetio/openapi/fleetio-parts-api-openapi.yml
- filename: fleetio-service-entries-api-openapi.yml
  format: yaml
  label: Fleetio Service Entries API
  slug: fleetio-service-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetio/openapi/fleetio-service-entries-api-openapi.yml
- filename: fleetio-service-reminders-api-openapi.yml
  format: yaml
  label: Fleetio Service Reminders API
  slug: fleetio-service-reminders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetio/openapi/fleetio-service-reminders-api-openapi.yml
- filename: fleetio-vehicles-api-openapi.yml
  format: yaml
  label: Fleetio Vehicles API
  slug: fleetio-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetio/openapi/fleetio-vehicles-api-openapi.yml
- filename: fleetio-webhooks-api-openapi.yml
  format: yaml
  label: Fleetio Webhooks API
  slug: fleetio-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetio/openapi/fleetio-webhooks-api-openapi.yml
- filename: fleetio-work-orders-api-openapi.yml
  format: yaml
  label: Fleetio Work Orders API
  slug: fleetio-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fleetio/openapi/fleetio-work-orders-api-openapi.yml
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
  domain: fleetio.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - google
  - openai
  - stripe
hosts:
- cert_expires: Feb 11 11:20:37 2027 GMT
  host: www.fleetio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 27 19:51:18 2027 GMT
  host: developer.fleetio.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 25 00:52:38 2027 GMT
  host: secure.fleetio.com
  hsts: true
  hsts_max_age: 2629746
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
name: Fleetio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fleetio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fleetio
provider_slug: fleetio
slug: fleetio-domain-security
source_filename: fleetio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fleetio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:20:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.fleetio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 19:51:18 2027 GMT\n  hsts: false\n- host: secure.fleetio.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 00:52:38 2027 GMT\n  hsts: true\n  hsts_max_age: 2629746\ndomains:\n- domain: fleetio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fleetio/security/fleetio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fleet Management
- Vehicles
- Maintenance
- Telematics
- Software-as-a-Service
---
