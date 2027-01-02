---
api_specs:
- filename: gp-connect-appointment-api-openapi.yml
  format: yaml
  label: GP Connect Appointment API
  slug: gp-connect-appointment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gp-connect/openapi/gp-connect-appointment-api-openapi.yml
- filename: gp-connect-documents-api-openapi.yml
  format: yaml
  label: GP Connect Documents API
  slug: gp-connect-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gp-connect/openapi/gp-connect-documents-api-openapi.yml
- filename: gp-connect-fhir-api-openapi.yml
  format: yaml
  label: GP Connect FHIR API
  slug: gp-connect-fhir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gp-connect/openapi/gp-connect-fhir-api-openapi.yml
- filename: gp-connect-meta-api-openapi.yml
  format: yaml
  label: GP Connect Meta API
  slug: gp-connect-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gp-connect/openapi/gp-connect-meta-api-openapi.yml
- filename: gp-connect-patient-api-openapi.yml
  format: yaml
  label: GP Connect Patient API
  slug: gp-connect-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gp-connect/openapi/gp-connect-patient-api-openapi.yml
- filename: gp-connect-slot-api-openapi.yml
  format: yaml
  label: GP Connect Slot API
  slug: gp-connect-slot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gp-connect/openapi/gp-connect-slot-api-openapi.yml
- filename: gp-connect-task-api-openapi.yml
  format: yaml
  label: GP Connect Task API
  slug: gp-connect-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gp-connect/openapi/gp-connect-task-api-openapi.yml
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
  domain: nhs.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
hosts:
- cert_expires: Jan 27 23:59:59 2027 GMT
  host: www.nhs.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 04:53:11 2027 GMT
  host: digital.nhs.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  2 23:59:59 2027 GMT
  host: sandbox.api.service.nhs.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: GP Connect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GP Connect, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GP Connect
provider_slug: gp-connect
slug: gp-connect-domain-security
source_filename: gp-connect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nhs.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: digital.nhs.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 04:53:11 2027 GMT\n  hsts: null\n- host: sandbox.api.service.nhs.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nhs.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gp-connect/security/gp-connect-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- NHS
- FHIR
- Healthcare
- GP Records
- Appointments
- Prescriptions
- Interoperability
- United Kingdom
- Patient Records
- Electronic Health Records
- FHIR STU3
---
