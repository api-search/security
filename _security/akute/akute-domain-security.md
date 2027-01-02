---
api_specs:
- filename: akute-appointments-api-openapi.yml
  format: yaml
  label: Akute Health Appointments API
  slug: akute-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akute/openapi/akute-appointments-api-openapi.yml
- filename: akute-documents-api-openapi.yml
  format: yaml
  label: Akute Health Documents API
  slug: akute-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akute/openapi/akute-documents-api-openapi.yml
- filename: akute-encounters-api-openapi.yml
  format: yaml
  label: Akute Health Encounters API
  slug: akute-encounters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akute/openapi/akute-encounters-api-openapi.yml
- filename: akute-labs-api-openapi.yml
  format: yaml
  label: Akute Health Labs API
  slug: akute-labs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akute/openapi/akute-labs-api-openapi.yml
- filename: akute-medications-api-openapi.yml
  format: yaml
  label: Akute Health Medications API
  slug: akute-medications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akute/openapi/akute-medications-api-openapi.yml
- filename: akute-patients-api-openapi.yml
  format: yaml
  label: Akute Health Patients API
  slug: akute-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akute/openapi/akute-patients-api-openapi.yml
- filename: akute-tasks-api-openapi.yml
  format: yaml
  label: Akute Health Tasks API
  slug: akute-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akute/openapi/akute-tasks-api-openapi.yml
- filename: akute-webhooks-api-openapi.yml
  format: yaml
  label: Akute Health Webhooks API
  slug: akute-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akute/openapi/akute-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: akutehealth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - postman
hosts:
- cert_expires: Feb  2 23:59:59 2027 GMT
  host: www.akutehealth.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 16:19:19 2027 GMT
  host: developer.akutehealth.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: api.akutehealth.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Akute Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Akute Health, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Akute Health
provider_slug: akute
slug: akute-domain-security
source_filename: akute-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.akutehealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.akutehealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 16:19:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.akutehealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: akutehealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n \
  \   published: false\n"
source_yaml_url: https://artifacts.apis.io/akute/security/akute-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Electronic Health Records
- FHIR
- Digital Health
- Telehealth
---
