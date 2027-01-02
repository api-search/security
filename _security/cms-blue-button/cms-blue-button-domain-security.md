---
api_specs:
- filename: cms-blue-button-coverage-api-openapi.yml
  format: yaml
  label: CMS Blue Button 2.0 Coverage API
  slug: cms-blue-button-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-blue-button/openapi/cms-blue-button-coverage-api-openapi.yml
- filename: cms-blue-button-explanationofbenefit-api-openapi.yml
  format: yaml
  label: CMS Blue Button 2.0 ExplanationOfBenefit API
  slug: cms-blue-button-explanationofbenefit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-blue-button/openapi/cms-blue-button-explanationofbenefit-api-openapi.yml
- filename: cms-blue-button-metadata-api-openapi.yml
  format: yaml
  label: CMS Blue Button 2.0 Metadata API
  slug: cms-blue-button-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-blue-button/openapi/cms-blue-button-metadata-api-openapi.yml
- filename: cms-blue-button-patient-api-openapi.yml
  format: yaml
  label: CMS Blue Button 2.0 Patient API
  slug: cms-blue-button-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-blue-button/openapi/cms-blue-button-patient-api-openapi.yml
- filename: cms-blue-button-user-info-api-openapi.yml
  format: yaml
  label: CMS Blue Button 2.0 User Info API
  slug: cms-blue-button-user-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cms-blue-button/openapi/cms-blue-button-user-info-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: cms.gov
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - google
  - microsoft
  - webex
hosts:
- cert_expires: Jan 22 23:59:59 2027 GMT
  host: bluebutton.cms.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 23:59:59 2027 GMT
  host: api.bluebutton.cms.gov
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 18:38:28 2027 GMT
  host: sandbox.bluebutton.cms.gov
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
name: CMS Blue Button 2.0 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CMS Blue Button 2.0, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: CMS Blue Button 2.0
provider_slug: cms-blue-button
slug: cms-blue-button-domain-security
source_filename: cms-blue-button-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: bluebutton.cms.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.bluebutton.cms.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sandbox.bluebutton.cms.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 18:38:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: cms.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cms-blue-button/security/cms-blue-button-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Blue Button
- CARIN
- Medicare
- FHIR
- Claims Data
- Patient Access
- Healthcare
- Government
---
