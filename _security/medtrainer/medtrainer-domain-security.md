---
api_specs:
- filename: medtrainer-departments-api-openapi.yml
  format: yaml
  label: MedTrainer Departments API
  slug: medtrainer-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medtrainer/openapi/medtrainer-departments-api-openapi.yml
- filename: medtrainer-divisions-api-openapi.yml
  format: yaml
  label: MedTrainer Divisions API
  slug: medtrainer-divisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medtrainer/openapi/medtrainer-divisions-api-openapi.yml
- filename: medtrainer-locations-api-openapi.yml
  format: yaml
  label: MedTrainer Locations API
  slug: medtrainer-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medtrainer/openapi/medtrainer-locations-api-openapi.yml
- filename: medtrainer-positions-api-openapi.yml
  format: yaml
  label: MedTrainer Positions API
  slug: medtrainer-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medtrainer/openapi/medtrainer-positions-api-openapi.yml
- filename: medtrainer-practitioner-categories-api-openapi.yml
  format: yaml
  label: MedTrainer Practitioner Categories API
  slug: medtrainer-practitioner-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medtrainer/openapi/medtrainer-practitioner-categories-api-openapi.yml
- filename: medtrainer-practitioners-api-openapi.yml
  format: yaml
  label: MedTrainer Practitioners API
  slug: medtrainer-practitioners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medtrainer/openapi/medtrainer-practitioners-api-openapi.yml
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
  domain: medtrainer.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 21 11:50:17 2027 GMT
  host: medtrainer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 11:19:42 2027 GMT
  host: api.medtrainer.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MedTrainer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MedTrainer, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: MedTrainer
provider_slug: medtrainer
slug: medtrainer-domain-security
source_filename: medtrainer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: medtrainer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 11:50:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.medtrainer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 11:19:42 2027 GMT\n  hsts: null\ndomains:\n- domain: medtrainer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - openai\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/medtrainer/security/medtrainer-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Compliance
- Credentialing
- LMS
- Provider Directory
- FHIR
- HL7
- Training
- Risk Management
- Software-as-a-Service
---
