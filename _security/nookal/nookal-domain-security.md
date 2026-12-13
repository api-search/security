---
api_specs:
- filename: nookal-appointments-api-openapi.yml
  format: yaml
  label: Nookal Appointments API
  slug: nookal-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nookal/openapi/nookal-appointments-api-openapi.yml
- filename: nookal-clinic-api-openapi.yml
  format: yaml
  label: Nookal Clinic API
  slug: nookal-clinic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nookal/openapi/nookal-clinic-api-openapi.yml
- filename: nookal-invoices-api-openapi.yml
  format: yaml
  label: Nookal Invoices API
  slug: nookal-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nookal/openapi/nookal-invoices-api-openapi.yml
- filename: nookal-patients-api-openapi.yml
  format: yaml
  label: Nookal Patients API
  slug: nookal-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nookal/openapi/nookal-patients-api-openapi.yml
- filename: nookal-verification-api-openapi.yml
  format: yaml
  label: Nookal Verification API
  slug: nookal-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nookal/openapi/nookal-verification-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "starfieldtech.com"
  - 0 issue "amazon.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "starfieldtech.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: nookal.com
  spf: true
hosts:
- cert_expires: Mar 10 01:17:07 2027 GMT
  host: www.nookal.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 10 01:17:07 2027 GMT
  host: api.nookal.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Nookal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nookal, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nookal
provider_slug: nookal
slug: nookal-domain-security
source_filename: nookal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nookal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 01:17:07 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: api.nookal.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 10 01:17:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: nookal.com\n  dnssec: false\n  caa:\n  - 0 issuewild \"starfieldtech.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"starfieldtech.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nookal/security/nookal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Practice Management
- Healthcare
- Allied Health
- Appointments
- Scheduling
- Patients
- Clinics
- Booking
- Physiotherapy
- Software-as-a-Service
---
