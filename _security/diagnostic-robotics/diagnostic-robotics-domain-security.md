---
api_specs:
- filename: diagnostic-robotics-api-auth-api-openapi.yml
  format: yaml
  label: Diagnostic Robotics API Auth API
  slug: diagnostic-robotics-api-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagnostic-robotics/openapi/diagnostic-robotics-api-auth-api-openapi.yml
- filename: diagnostic-robotics-dataset-upload-api-api-openapi.yml
  format: yaml
  label: Diagnostic Robotics Dataset Upload API
  slug: diagnostic-robotics-dataset-upload-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagnostic-robotics/openapi/diagnostic-robotics-dataset-upload-api-api-openapi.yml
- filename: diagnostic-robotics-default-api-openapi.yml
  format: yaml
  label: Diagnostic Robotics Default API
  slug: diagnostic-robotics-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagnostic-robotics/openapi/diagnostic-robotics-default-api-openapi.yml
- filename: diagnostic-robotics-patient-profile-api-openapi.yml
  format: yaml
  label: Diagnostic Robotics Patient Profile API
  slug: diagnostic-robotics-patient-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagnostic-robotics/openapi/diagnostic-robotics-patient-profile-api-openapi.yml
- filename: diagnostic-robotics-patients-v2-api-openapi.yml
  format: yaml
  label: Diagnostic Robotics Patients v2 API
  slug: diagnostic-robotics-patients-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagnostic-robotics/openapi/diagnostic-robotics-patients-v2-api-openapi.yml
- filename: diagnostic-robotics-questions-v2-api-openapi.yml
  format: yaml
  label: Diagnostic Robotics Questions v2 API
  slug: diagnostic-robotics-questions-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagnostic-robotics/openapi/diagnostic-robotics-questions-v2-api-openapi.yml
- filename: diagnostic-robotics-risk-adjustment-profile-api-openapi.yml
  format: yaml
  label: Diagnostic Robotics Risk Adjustment Profile API
  slug: diagnostic-robotics-risk-adjustment-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagnostic-robotics/openapi/diagnostic-robotics-risk-adjustment-profile-api-openapi.yml
- filename: diagnostic-robotics-risk-list-api-api-openapi.yml
  format: yaml
  label: Diagnostic Robotics Risk List API
  slug: diagnostic-robotics-risk-list-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagnostic-robotics/openapi/diagnostic-robotics-risk-list-api-api-openapi.yml
- filename: diagnostic-robotics-risk-profile-api-openapi.yml
  format: yaml
  label: Diagnostic Robotics Risk Profile API
  slug: diagnostic-robotics-risk-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagnostic-robotics/openapi/diagnostic-robotics-risk-profile-api-openapi.yml
- filename: diagnostic-robotics-visits-api-openapi.yml
  format: yaml
  label: Diagnostic Robotics Visits API
  slug: diagnostic-robotics-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagnostic-robotics/openapi/diagnostic-robotics-visits-api-openapi.yml
- filename: diagnostic-robotics-visits-v2-api-openapi.yml
  format: yaml
  label: Diagnostic Robotics Visits v2 API
  slug: diagnostic-robotics-visits-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagnostic-robotics/openapi/diagnostic-robotics-visits-v2-api-openapi.yml
- filename: diagnostic-robotics-widgets-api-api-openapi.yml
  format: yaml
  label: Diagnostic Robotics Widgets API
  slug: diagnostic-robotics-widgets-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/diagnostic-robotics/openapi/diagnostic-robotics-widgets-api-api-openapi.yml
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
  domain: diagnosticrobotics.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - slack
hosts:
- cert_expires: Feb 10 12:06:02 2027 GMT
  host: diagnosticrobotics.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 09:13:33 2027 GMT
  host: docs.diagnosticrobotics.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 23 19:48:19 2027 GMT
  host: sandbox.precision-population-health.diagnosticrobotics.com
  hsts: true
  hsts_max_age: 31536000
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
name: Diagnostic Robotics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Diagnostic Robotics, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Diagnostic Robotics
provider_slug: diagnostic-robotics
slug: diagnostic-robotics-domain-security
source_filename: diagnostic-robotics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: diagnosticrobotics.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 12:06:02 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.diagnosticrobotics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 09:13:33 2027 GMT\n  hsts: null\n- host: sandbox.precision-population-health.diagnosticrobotics.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 19:48:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: diagnosticrobotics.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - atlassian\n  - google\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/diagnostic-robotics/security/diagnostic-robotics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Healthcare
- Clinical AI
- Population Health
- Risk Adjustment
- Predictive Analytics
- triage
- FHIR
- Claims Data
- Care Management
- Payers
- Medical Coding
---
