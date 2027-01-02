---
api_specs:
- filename: heidi-health-ask-heidi-api-openapi.yml
  format: yaml
  label: Heidi Health Ask Heidi API
  slug: heidi-health-ask-heidi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-ask-heidi-api-openapi.yml
- filename: heidi-health-authentication-api-openapi.yml
  format: yaml
  label: Heidi Health Authentication API
  slug: heidi-health-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-authentication-api-openapi.yml
- filename: heidi-health-clinical-coding-api-openapi.yml
  format: yaml
  label: Heidi Health Clinical Coding API
  slug: heidi-health-clinical-coding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-clinical-coding-api-openapi.yml
- filename: heidi-health-consult-notes-api-openapi.yml
  format: yaml
  label: Heidi Health Consult Notes API
  slug: heidi-health-consult-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-consult-notes-api-openapi.yml
- filename: heidi-health-documents-api-openapi.yml
  format: yaml
  label: Heidi Health Documents API
  slug: heidi-health-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-documents-api-openapi.yml
- filename: heidi-health-patient-profiles-api-openapi.yml
  format: yaml
  label: Heidi Health Patient Profiles API
  slug: heidi-health-patient-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-patient-profiles-api-openapi.yml
- filename: heidi-health-session-context-api-openapi.yml
  format: yaml
  label: Heidi Health Session Context API
  slug: heidi-health-session-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-session-context-api-openapi.yml
- filename: heidi-health-sessions-api-openapi.yml
  format: yaml
  label: Heidi Health Sessions API
  slug: heidi-health-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-sessions-api-openapi.yml
- filename: heidi-health-templates-api-openapi.yml
  format: yaml
  label: Heidi Health Templates API
  slug: heidi-health-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-templates-api-openapi.yml
- filename: heidi-health-transcription-api-openapi.yml
  format: yaml
  label: Heidi Health Transcription API
  slug: heidi-health-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-transcription-api-openapi.yml
- filename: heidi-health-heidi-api-api-openapi.yml
  format: yaml
  label: Heidi Health Heidi API
  slug: heidi-health-heidi-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/heidi-health/openapi/heidi-health-heidi-api-api-openapi.yml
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
  domain: heidihealth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - google
  - microsoft
  - notion
  - openai
  - slack
  - stripe
hosts:
- cert_expires: Mar 14 15:50:00 2027 GMT
  host: www.heidihealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 22 23:59:59 2027 GMT
  host: au.api.heidihealth.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: registrar.api.heidihealth.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Heidi Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Heidi Health, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Heidi Health
provider_slug: heidi-health
slug: heidi-health-domain-security
source_filename: heidi-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.heidihealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 15:50:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: au.api.heidihealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 22 23:59:59 2027 GMT\n  hsts: null\n- host: registrar.api.heidihealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: heidihealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  - notion\n  - openai\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heidi-health/security/heidi-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Health Tech
- AI Medical Scribe
- Ambient AI
- Clinical Documentation
- Clinical Decision Support
- Artificial Intelligence
- Speech-to-Text
- Transcription
- EHR Integration
- Electronic Health Records
- Telehealth
- Clinical Coding
- ICD-10
- SNOMED
- HIPAA
- GDPR
- SOC 2
- ISO 27001
- ISO 42001
- Wearables
- Voice
- Audio
- Australia
- Melbourne
---
