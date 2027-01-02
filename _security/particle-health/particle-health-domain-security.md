---
api_specs:
- filename: particle-health-authentication-api-openapi.yml
  format: yaml
  label: Particle Health Authentication API
  slug: particle-health-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-authentication-api-openapi.yml
- filename: particle-health-batches-api-openapi.yml
  format: yaml
  label: Particle Health Batches API
  slug: particle-health-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-batches-api-openapi.yml
- filename: particle-health-ccda-api-openapi.yml
  format: yaml
  label: Particle Health CCDA API
  slug: particle-health-ccda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-ccda-api-openapi.yml
- filename: particle-health-deltas-api-openapi.yml
  format: yaml
  label: Particle Health Deltas API
  slug: particle-health-deltas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-deltas-api-openapi.yml
- filename: particle-health-documents-api-openapi.yml
  format: yaml
  label: Particle Health Documents API
  slug: particle-health-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-documents-api-openapi.yml
- filename: particle-health-fhir-api-openapi.yml
  format: yaml
  label: Particle Health FHIR API
  slug: particle-health-fhir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-fhir-api-openapi.yml
- filename: particle-health-files-api-openapi.yml
  format: yaml
  label: Particle Health Files API
  slug: particle-health-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-files-api-openapi.yml
- filename: particle-health-flat-api-openapi.yml
  format: yaml
  label: Particle Health Flat API
  slug: particle-health-flat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-flat-api-openapi.yml
- filename: particle-health-hl7v2-api-openapi.yml
  format: yaml
  label: Particle Health HL7v2 API
  slug: particle-health-hl7v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-hl7v2-api-openapi.yml
- filename: particle-health-networkparticipants-api-openapi.yml
  format: yaml
  label: Particle Health NetworkParticipants API
  slug: particle-health-networkparticipants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-networkparticipants-api-openapi.yml
- filename: particle-health-notifications-api-openapi.yml
  format: yaml
  label: Particle Health Notifications API
  slug: particle-health-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-notifications-api-openapi.yml
- filename: particle-health-patients-api-openapi.yml
  format: yaml
  label: Particle Health Patients API
  slug: particle-health-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-patients-api-openapi.yml
- filename: particle-health-projects-api-openapi.yml
  format: yaml
  label: Particle Health Projects API
  slug: particle-health-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-projects-api-openapi.yml
- filename: particle-health-providermap-api-openapi.yml
  format: yaml
  label: Particle Health ProviderMap API
  slug: particle-health-providermap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-providermap-api-openapi.yml
- filename: particle-health-queries-api-openapi.yml
  format: yaml
  label: Particle Health Queries API
  slug: particle-health-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-queries-api-openapi.yml
- filename: particle-health-signal-api-openapi.yml
  format: yaml
  label: Particle Health Signal API
  slug: particle-health-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-signal-api-openapi.yml
- filename: particle-health-subscriptions-api-openapi.yml
  format: yaml
  label: Particle Health Subscriptions API
  slug: particle-health-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-health/openapi/particle-health-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: particlehealth.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - notion
hosts:
- cert_expires: Feb  3 22:37:16 2027 GMT
  host: particlehealth.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 23:16:14 2027 GMT
  host: docs.particlehealth.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Jan 31 09:26:22 2027 GMT
  host: api.particlehealth.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Particle Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Particle Health, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Particle Health
provider_slug: particle-health
slug: particle-health-domain-security
source_filename: particle-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: particlehealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 22:37:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.particlehealth.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 23:16:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.particlehealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 09:26:22 2027 GMT\n  hsts: null\ndomains:\n- domain: particlehealth.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n\
  \  - google\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/particle-health/security/particle-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- ADT
- C-CDA
- Care Coordination
- Carequality
- Clinical Data
- Common Well
- Deltas
- eHealth Exchange
- Electronic Health Records
- FHIR
- Health Data
- Health Information Exchange
- Healthcare
- HIE
- HL7
- HL7v2
- Interoperability
- Medical Records
- Patients
- Pharmacy
- QHIN
- Surescripts
- TEFCA
- USCDI
---
