---
api_specs:
- filename: cambio-healthcare-systems-booked-appointments-api-openapi.yml
  format: yaml
  label: Cambio Healthcare Systems Booked Appointments API
  slug: cambio-healthcare-systems-booked-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-healthcare-systems/openapi/cambio-healthcare-systems-booked-appointments-api-openapi.yml
- filename: cambio-healthcare-systems-default-api-openapi.yml
  format: yaml
  label: Cambio Healthcare Systems * API
  slug: cambio-healthcare-systems-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-healthcare-systems/openapi/cambio-healthcare-systems-default-api-openapi.yml
- filename: cambio-healthcare-systems-payment-notice-api-openapi.yml
  format: yaml
  label: Cambio Healthcare Systems Payment Notice API
  slug: cambio-healthcare-systems-payment-notice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-healthcare-systems/openapi/cambio-healthcare-systems-payment-notice-api-openapi.yml
- filename: cambio-healthcare-systems-protocol-api-openapi.yml
  format: yaml
  label: Cambio Healthcare Systems Protocol API
  slug: cambio-healthcare-systems-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-healthcare-systems/openapi/cambio-healthcare-systems-protocol-api-openapi.yml
- filename: cambio-healthcare-systems-well-known-api-openapi.yml
  format: yaml
  label: Cambio Healthcare Systems .well Known API
  slug: cambio-healthcare-systems-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cambio-healthcare-systems/openapi/cambio-healthcare-systems-well-known-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: cambiogroup.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cambio.se
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - google
hosts:
- cert_expires: Jan 19 13:41:51 2027 GMT
  host: www.cambiogroup.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 12:48:28 2027 GMT
  host: fhir.openservices.cambio.se
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Jan 24 12:48:28 2027 GMT
  host: api.openservices.cambio.se
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cambio Healthcare Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cambio Healthcare Systems, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Cambio Healthcare Systems
provider_slug: cambio-healthcare-systems
slug: cambio-healthcare-systems-domain-security
source_filename: cambio-healthcare-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cambiogroup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 13:41:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: fhir.openservices.cambio.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 24 12:48:28 2027 GMT\n  hsts: false\n- host: api.openservices.cambio.se\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 12:48:28 2027 GMT\n  hsts: null\ndomains:\n- domain: cambiogroup.com\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cambio.se\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cambio-healthcare-systems/security/cambio-healthcare-systems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Electronic Health Records
- Clinical Decision Support
- FHIR
- HL7
- Interoperability
- Health IT
- Sweden
- Nordic
- Patient Data
- Medical Records
- openEHR
- SMART on FHIR
- Company
---
