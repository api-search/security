---
api_specs:
- filename: emis-health-appointments-api-openapi.yml
  format: yaml
  label: EMIS Health Appointments API
  slug: emis-health-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emis-health/openapi/emis-health-appointments-api-openapi.yml
- filename: emis-health-cors-api-openapi.yml
  format: yaml
  label: EMIS Health CORS API
  slug: emis-health-cors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emis-health/openapi/emis-health-cors-api-openapi.yml
- filename: emis-health-health-api-openapi.yml
  format: yaml
  label: EMIS Health API
  slug: emis-health-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emis-health/openapi/emis-health-health-api-openapi.yml
- filename: emis-health-medicalrecord-api-openapi.yml
  format: yaml
  label: EMIS Health Medical Record API
  slug: emis-health-medicalrecord-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emis-health/openapi/emis-health-medicalrecord-api-openapi.yml
- filename: emis-health-organisation-api-openapi.yml
  format: yaml
  label: EMIS Health Organisation API
  slug: emis-health-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emis-health/openapi/emis-health-organisation-api-openapi.yml
- filename: emis-health-patient-api-openapi.yml
  format: yaml
  label: EMIS Health Patient API
  slug: emis-health-patient-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emis-health/openapi/emis-health-patient-api-openapi.yml
- filename: emis-health-patientmatching-api-openapi.yml
  format: yaml
  label: EMIS Health Patient Matching API
  slug: emis-health-patientmatching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emis-health/openapi/emis-health-patientmatching-api-openapi.yml
- filename: emis-health-search-api-openapi.yml
  format: yaml
  label: EMIS Health Search API
  slug: emis-health-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emis-health/openapi/emis-health-search-api-openapi.yml
- filename: emis-health-swagger-api-openapi.yml
  format: yaml
  label: EMIS Health Swagger API
  slug: emis-health-swagger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emis-health/openapi/emis-health-swagger-api-openapi.yml
- filename: emis-health-user-api-openapi.yml
  format: yaml
  label: EMIS Health User API
  slug: emis-health-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emis-health/openapi/emis-health-user-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: emishealth.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - miro
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: emis-x.uk
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jun 29 00:32:14 2027 GMT
  host: www.emishealth.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  6 15:13:43 2027 GMT
  host: docs.partner.emis-x.uk
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: api.platform.emis-x.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: EMIS Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EMIS Health, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: EMIS Health
provider_slug: emis-health
slug: emis-health-domain-security
source_filename: emis-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.emishealth.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:32:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.partner.emis-x.uk\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  6 15:13:43 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.platform.emis-x.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: emishealth.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - miro\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n \
  \ bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: emis-x.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/emis-health/security/emis-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Healthcare
- United Kingdom
- Electronic Health Records
- Interoperability
- HL7
- FHIR
- Primary Care
- NHS
- Clinical Data
- Electronic Patient Record
---
