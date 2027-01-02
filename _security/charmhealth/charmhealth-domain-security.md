---
api_specs:
- filename: charmhealth-appointment-api-openapi.yml
  format: yaml
  label: CharmHealth Appointment API
  slug: charmhealth-appointment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-appointment-api-openapi.yml
- filename: charmhealth-capability-api-openapi.yml
  format: yaml
  label: CharmHealth Capability API
  slug: charmhealth-capability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-capability-api-openapi.yml
- filename: charmhealth-careteam-api-openapi.yml
  format: yaml
  label: CharmHealth CareTeam API
  slug: charmhealth-careteam-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-careteam-api-openapi.yml
- filename: charmhealth-condition-api-openapi.yml
  format: yaml
  label: CharmHealth Condition API
  slug: charmhealth-condition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-condition-api-openapi.yml
- filename: charmhealth-encounter-api-openapi.yml
  format: yaml
  label: CharmHealth Encounter API
  slug: charmhealth-encounter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-encounter-api-openapi.yml
- filename: charmhealth-immunization-api-openapi.yml
  format: yaml
  label: CharmHealth Immunization API
  slug: charmhealth-immunization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-immunization-api-openapi.yml
- filename: charmhealth-observation-api-openapi.yml
  format: yaml
  label: CharmHealth Observation API
  slug: charmhealth-observation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-observation-api-openapi.yml
- filename: charmhealth-organization-api-openapi.yml
  format: yaml
  label: CharmHealth Organization API
  slug: charmhealth-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-organization-api-openapi.yml
- filename: charmhealth-patient-api-openapi.yml
  format: yaml
  label: CharmHealth Patient API
  slug: charmhealth-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-patient-api-openapi.yml
- filename: charmhealth-practitioner-api-openapi.yml
  format: yaml
  label: CharmHealth Practitioner API
  slug: charmhealth-practitioner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-practitioner-api-openapi.yml
- filename: charmhealth-allergy-intolerance-api-openapi.yml
  format: yaml
  label: CharmHealth Allergy Intolerance API
  slug: charmhealth-allergy-intolerance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-allergy-intolerance-api-openapi.yml
- filename: charmhealth-care-plan-api-openapi.yml
  format: yaml
  label: CharmHealth Care plan API
  slug: charmhealth-care-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-care-plan-api-openapi.yml
- filename: charmhealth-document-reference-api-openapi.yml
  format: yaml
  label: CharmHealth Document Reference API
  slug: charmhealth-document-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-document-reference-api-openapi.yml
- filename: charmhealth-medication-request-api-openapi.yml
  format: yaml
  label: CharmHealth Medication Request API
  slug: charmhealth-medication-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charmhealth/openapi/charmhealth-medication-request-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "digicert.com"
  - 0 issuewild "sectigo.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: charmhealth.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: charmtracker.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 19 23:59:59 2027 GMT
  host: www.charmhealth.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: ehr2.charmtracker.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CharmHealth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CharmHealth, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CharmHealth
provider_slug: charmhealth
slug: charmhealth-domain-security
source_filename: charmhealth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.charmhealth.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 19 23:59:59 2027 GMT\n  hsts: false\n- host: ehr2.charmtracker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: charmhealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: charmtracker.com\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/charmhealth/security/charmhealth-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Electronic Health Records
- FHIR
- Healthcare
- HL7
- Patient Engagement
- Patients
- SMART on FHIR
- US Core
---
