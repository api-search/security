---
api_specs:
- filename: ezyvet-animals-api-openapi.yml
  format: yaml
  label: ezyVet Animals API
  slug: ezyvet-animals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezyvet/openapi/ezyvet-animals-api-openapi.yml
- filename: ezyvet-appointments-api-openapi.yml
  format: yaml
  label: ezyVet Appointments API
  slug: ezyvet-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezyvet/openapi/ezyvet-appointments-api-openapi.yml
- filename: ezyvet-authentication-api-openapi.yml
  format: yaml
  label: ezyVet Authentication API
  slug: ezyvet-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezyvet/openapi/ezyvet-authentication-api-openapi.yml
- filename: ezyvet-consultations-api-openapi.yml
  format: yaml
  label: ezyVet Consultations API
  slug: ezyvet-consultations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezyvet/openapi/ezyvet-consultations-api-openapi.yml
- filename: ezyvet-contacts-api-openapi.yml
  format: yaml
  label: ezyVet Contacts API
  slug: ezyvet-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezyvet/openapi/ezyvet-contacts-api-openapi.yml
- filename: ezyvet-diagnostics-api-openapi.yml
  format: yaml
  label: ezyVet Diagnostics API
  slug: ezyvet-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezyvet/openapi/ezyvet-diagnostics-api-openapi.yml
- filename: ezyvet-invoices-api-openapi.yml
  format: yaml
  label: ezyVet Invoices API
  slug: ezyvet-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezyvet/openapi/ezyvet-invoices-api-openapi.yml
- filename: ezyvet-prescriptions-api-openapi.yml
  format: yaml
  label: ezyVet Prescriptions API
  slug: ezyvet-prescriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezyvet/openapi/ezyvet-prescriptions-api-openapi.yml
- filename: ezyvet-products-api-openapi.yml
  format: yaml
  label: ezyVet Products API
  slug: ezyvet-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezyvet/openapi/ezyvet-products-api-openapi.yml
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
  domain: ezyvet.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: www.ezyvet.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 24 09:22:06 2027 GMT
  host: developers.ezyvet.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: api.ezyvet.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ezyVet Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ezyVet, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ezyVet
provider_slug: ezyvet
slug: ezyvet-domain-security
source_filename: ezyvet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ezyvet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.ezyvet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 09:22:06 2027 GMT\n  hsts: false\n- host: api.ezyvet.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ezyvet.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ezyvet/security/ezyvet-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Veterinary
- Practice Management
- PIMS
- Healthcare
- Animal Health
- IDEXX
---
