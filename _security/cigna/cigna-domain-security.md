---
api_specs:
- filename: cigna-bulk-data-api-openapi.yml
  format: yaml
  label: Cigna Bulk Data API
  slug: cigna-bulk-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-bulk-data-api-openapi.yml
- filename: cigna-condition-api-openapi.yml
  format: yaml
  label: Cigna Condition API
  slug: cigna-condition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-condition-api-openapi.yml
- filename: cigna-coverage-api-openapi.yml
  format: yaml
  label: Cigna Coverage API
  slug: cigna-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-coverage-api-openapi.yml
- filename: cigna-encounter-api-openapi.yml
  format: yaml
  label: Cigna Encounter API
  slug: cigna-encounter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-encounter-api-openapi.yml
- filename: cigna-explanationofbenefit-api-openapi.yml
  format: yaml
  label: Cigna ExplanationOfBenefit API
  slug: cigna-explanationofbenefit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-explanationofbenefit-api-openapi.yml
- filename: cigna-location-api-openapi.yml
  format: yaml
  label: Cigna Location API
  slug: cigna-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-location-api-openapi.yml
- filename: cigna-medicationknowledge-api-openapi.yml
  format: yaml
  label: Cigna MedicationKnowledge API
  slug: cigna-medicationknowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-medicationknowledge-api-openapi.yml
- filename: cigna-observation-api-openapi.yml
  format: yaml
  label: Cigna Observation API
  slug: cigna-observation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-observation-api-openapi.yml
- filename: cigna-organization-api-openapi.yml
  format: yaml
  label: Cigna Organization API
  slug: cigna-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-organization-api-openapi.yml
- filename: cigna-practitioner-api-openapi.yml
  format: yaml
  label: Cigna Practitioner API
  slug: cigna-practitioner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-practitioner-api-openapi.yml
- filename: cigna-healthcare-service-api-openapi.yml
  format: yaml
  label: Cigna Healthcare Service API
  slug: cigna-healthcare-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-healthcare-service-api-openapi.yml
- filename: cigna-insurance-plan-api-openapi.yml
  format: yaml
  label: Cigna Insurance Plan API
  slug: cigna-insurance-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-insurance-plan-api-openapi.yml
- filename: cigna-medication-request-api-openapi.yml
  format: yaml
  label: Cigna Medication Request API
  slug: cigna-medication-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-medication-request-api-openapi.yml
- filename: cigna-patient-api-openapi.yml
  format: yaml
  label: Cigna Patient API
  slug: cigna-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-patient-api-openapi.yml
- filename: cigna-practitioner-role-api-openapi.yml
  format: yaml
  label: Cigna Practitioner Role API
  slug: cigna-practitioner-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cigna/openapi/cigna-practitioner-role-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: cigna.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - webex
hosts:
- cert_expires: May 27 23:59:59 2027 GMT
  host: www.cigna.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: developer.cigna.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 14 23:59:59 2027 GMT
  host: fhir.cigna.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Cigna Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cigna, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Cigna
provider_slug: cigna
slug: cigna-domain-security
source_filename: cigna-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cigna.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.cigna.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: fhir.cigna.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: cigna.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - webex\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cigna/security/cigna-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- CMS Interoperability
- Da Vinci
- Drug Formulary
- FHIR
- Health Insurance
- Healthcare
- Patient Access
- Provider Directory
- SMART on FHIR
- Fortune 100
---
