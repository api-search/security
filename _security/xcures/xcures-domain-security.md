---
api_specs:
- filename: xcures-application-api-openapi.yml
  format: yaml
  label: xCures Application API
  slug: xcures-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcures/openapi/xcures-application-api-openapi.yml
- filename: xcures-checklist-api-openapi.yml
  format: yaml
  label: xCures Checklist API
  slug: xcures-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcures/openapi/xcures-checklist-api-openapi.yml
- filename: xcures-clinical-concepts-api-openapi.yml
  format: yaml
  label: xCures Clinical Concepts API
  slug: xcures-clinical-concepts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcures/openapi/xcures-clinical-concepts-api-openapi.yml
- filename: xcures-document-api-openapi.yml
  format: yaml
  label: xCures Document API
  slug: xcures-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcures/openapi/xcures-document-api-openapi.yml
- filename: xcures-fhir-api-openapi.yml
  format: yaml
  label: xCures FHIR API
  slug: xcures-fhir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcures/openapi/xcures-fhir-api-openapi.yml
- filename: xcures-project-api-openapi.yml
  format: yaml
  label: xCures Project API
  slug: xcures-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcures/openapi/xcures-project-api-openapi.yml
- filename: xcures-query-api-openapi.yml
  format: yaml
  label: xCures Query API
  slug: xcures-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcures/openapi/xcures-query-api-openapi.yml
- filename: xcures-reciprocity-template-api-openapi.yml
  format: yaml
  label: xCures Reciprocity Template API
  slug: xcures-reciprocity-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcures/openapi/xcures-reciprocity-template-api-openapi.yml
- filename: xcures-subject-api-openapi.yml
  format: yaml
  label: xCures Subject API
  slug: xcures-subject-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcures/openapi/xcures-subject-api-openapi.yml
- filename: xcures-summary-api-openapi.yml
  format: yaml
  label: xCures Summary API
  slug: xcures-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcures/openapi/xcures-summary-api-openapi.yml
- filename: xcures-oauth-api-openapi.yml
  format: yaml
  label: xCures O Auth API
  slug: xcures-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xcures/openapi/xcures-oauth-api-openapi.yml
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
  domain: xcures.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - facebook
  - globalsign
  - google
  - openai
hosts:
- cert_expires: Feb 14 11:56:53 2027 GMT
  host: xcures.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:09:27 2027 GMT
  host: docs.xcures.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  3 23:59:59 2027 GMT
  host: partner.xcures.com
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
name: xCures Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for xCures, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: xCures
provider_slug: xcures
slug: xcures-domain-security
source_filename: xcures-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xcures.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:56:53 2027 GMT\n  hsts: false\n- host: docs.xcures.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:09:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: partner.xcures.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: xcures.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - facebook\n  - globalsign\n  - google\n  - openai\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xcures/security/xcures-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Healthcare
- Medical Records
- Interoperability
- FHIR
- Oncology
- Real-World Data
- Clinical Data
- Artificial Intelligence
- TEFCA
- Carequality
- Patient Data
- HITRUST
- HIPAA
- A2A
---
