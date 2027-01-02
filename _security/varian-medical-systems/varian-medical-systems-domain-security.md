---
api_specs:
- filename: varian-medical-systems-condition-api-openapi.yml
  format: yaml
  label: Varian Medical Systems Condition API
  slug: varian-medical-systems-condition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varian-medical-systems/openapi/varian-medical-systems-condition-api-openapi.yml
- filename: varian-medical-systems-diagnosticreport-api-openapi.yml
  format: yaml
  label: Varian Medical Systems DiagnosticReport API
  slug: varian-medical-systems-diagnosticreport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varian-medical-systems/openapi/varian-medical-systems-diagnosticreport-api-openapi.yml
- filename: varian-medical-systems-goal-api-openapi.yml
  format: yaml
  label: Varian Medical Systems Goal API
  slug: varian-medical-systems-goal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varian-medical-systems/openapi/varian-medical-systems-goal-api-openapi.yml
- filename: varian-medical-systems-metadata-api-openapi.yml
  format: yaml
  label: Varian Medical Systems Metadata API
  slug: varian-medical-systems-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varian-medical-systems/openapi/varian-medical-systems-metadata-api-openapi.yml
- filename: varian-medical-systems-observation-api-openapi.yml
  format: yaml
  label: Varian Medical Systems Observation API
  slug: varian-medical-systems-observation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varian-medical-systems/openapi/varian-medical-systems-observation-api-openapi.yml
- filename: varian-medical-systems-patient-api-openapi.yml
  format: yaml
  label: Varian Medical Systems Patient API
  slug: varian-medical-systems-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varian-medical-systems/openapi/varian-medical-systems-patient-api-openapi.yml
- filename: varian-medical-systems-procedure-api-openapi.yml
  format: yaml
  label: Varian Medical Systems Procedure API
  slug: varian-medical-systems-procedure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varian-medical-systems/openapi/varian-medical-systems-procedure-api-openapi.yml
- filename: varian-medical-systems-allergy-intolerance-api-openapi.yml
  format: yaml
  label: Varian Medical Systems Allergy Intolerance API
  slug: varian-medical-systems-allergy-intolerance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varian-medical-systems/openapi/varian-medical-systems-allergy-intolerance-api-openapi.yml
- filename: varian-medical-systems-care-plan-api-openapi.yml
  format: yaml
  label: Varian Medical Systems Care plan API
  slug: varian-medical-systems-care-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varian-medical-systems/openapi/varian-medical-systems-care-plan-api-openapi.yml
- filename: varian-medical-systems-document-reference-api-openapi.yml
  format: yaml
  label: Varian Medical Systems Document Reference API
  slug: varian-medical-systems-document-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varian-medical-systems/openapi/varian-medical-systems-document-reference-api-openapi.yml
- filename: varian-medical-systems-medication-request-api-openapi.yml
  format: yaml
  label: Varian Medical Systems Medication Request API
  slug: varian-medical-systems-medication-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/varian-medical-systems/openapi/varian-medical-systems-medication-request-api-openapi.yml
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
  domain: dynamicfhir.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: varian.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - atlassian
  - microsoft
hosts:
- cert_expires: Mar 31 20:32:30 2027 GMT
  host: varian.dynamicfhir.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 26 15:06:32 2027 GMT
  host: www.varian.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 26 15:06:32 2027 GMT
  host: cancercare.siemens-healthineers.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Varian Medical Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Varian Medical Systems, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Varian Medical Systems
provider_slug: varian-medical-systems
slug: varian-medical-systems-domain-security
source_filename: varian-medical-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: varian.dynamicfhir.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 31 20:32:30 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: www.varian.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 15:06:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: cancercare.siemens-healthineers.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 15:06:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: dynamicfhir.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ varian.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - atlassian\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/varian-medical-systems/security/varian-medical-systems-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Healthcare
- Oncology
- Medical Devices
- FHIR
- Radiation Oncology
- Health IT
- Fortune 1000
---
