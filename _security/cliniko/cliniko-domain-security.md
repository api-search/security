---
api_specs:
- filename: cliniko-appointment-types-api-openapi.yml
  format: yaml
  label: Cliniko Appointment Types API
  slug: cliniko-appointment-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliniko/openapi/cliniko-appointment-types-api-openapi.yml
- filename: cliniko-appointments-api-openapi.yml
  format: yaml
  label: Cliniko Appointments API
  slug: cliniko-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliniko/openapi/cliniko-appointments-api-openapi.yml
- filename: cliniko-businesses-api-openapi.yml
  format: yaml
  label: Cliniko Businesses API
  slug: cliniko-businesses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliniko/openapi/cliniko-businesses-api-openapi.yml
- filename: cliniko-invoices-api-openapi.yml
  format: yaml
  label: Cliniko Invoices API
  slug: cliniko-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliniko/openapi/cliniko-invoices-api-openapi.yml
- filename: cliniko-patients-api-openapi.yml
  format: yaml
  label: Cliniko Patients API
  slug: cliniko-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliniko/openapi/cliniko-patients-api-openapi.yml
- filename: cliniko-practitioners-api-openapi.yml
  format: yaml
  label: Cliniko Practitioners API
  slug: cliniko-practitioners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliniko/openapi/cliniko-practitioners-api-openapi.yml
- filename: cliniko-treatment-notes-api-openapi.yml
  format: yaml
  label: Cliniko Treatment Notes API
  slug: cliniko-treatment-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cliniko/openapi/cliniko-treatment-notes-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: cliniko.com
  spf: true
hosts:
- cert_expires: Jan  8 00:43:53 2027 GMT
  host: www.cliniko.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: api.au1.cliniko.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Cliniko Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cliniko, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Cliniko
provider_slug: cliniko
slug: cliniko-domain-security
source_filename: cliniko-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cliniko.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 00:43:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.au1.cliniko.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: cliniko.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cliniko/security/cliniko-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Practice Management
- Healthcare
- Allied Health
- Appointments
- Scheduling
- Patients
- Electronic Health Records
- Clinics
- Booking
- Software-as-a-Service
---
