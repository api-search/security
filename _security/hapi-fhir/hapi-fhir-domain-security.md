---
api_specs:
- filename: hapi-fhir-fhir-api-openapi.yml
  format: yaml
  label: HAPI FHIR Fhir API
  slug: hapi-fhir-fhir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hapi-fhir/openapi/hapi-fhir-fhir-api-openapi.yml
- filename: hapi-fhir-patient-api-openapi.yml
  format: yaml
  label: HAPI FHIR Patient API
  slug: hapi-fhir-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hapi-fhir/openapi/hapi-fhir-patient-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: hapifhir.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 05:33:39 2027 GMT
  host: hapifhir.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: HAPI FHIR Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for HAPI FHIR, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: HAPI FHIR
provider_slug: hapi-fhir
slug: hapi-fhir-domain-security
source_filename: hapi-fhir-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hapifhir.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  1 05:33:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hapifhir.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hapi-fhir/security/hapi-fhir-domain-security.yml
summary_line: TLSv1.2 · HSTS
tags:
- Healthcare
- Interoperability
- Open Source
- Java
- FHIR
---
