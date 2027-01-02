---
api_specs:
- filename: personio-absence-periods-api-openapi.yml
  format: yaml
  label: Personio Absence Periods API
  slug: personio-absence-periods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-absence-periods-api-openapi.yml
- filename: personio-auth-api-openapi.yml
  format: yaml
  label: Personio Auth API
  slug: personio-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-auth-api-openapi.yml
- filename: personio-persons-api-openapi.yml
  format: yaml
  label: Personio Persons API
  slug: personio-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-persons-api-openapi.yml
- filename: personio-projects-api-openapi.yml
  format: yaml
  label: Personio Projects API
  slug: personio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-projects-api-openapi.yml
- filename: personio-webhooks-api-openapi.yml
  format: yaml
  label: Personio Webhooks API
  slug: personio-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-webhooks-api-openapi.yml
- filename: personio-absences-api-openapi.yml
  format: yaml
  label: Personio Absences API
  slug: personio-absences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-absences-api-openapi.yml
- filename: personio-application-api-openapi.yml
  format: yaml
  label: Personio Application API
  slug: personio-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-application-api-openapi.yml
- filename: personio-application-documents-api-openapi.yml
  format: yaml
  label: Personio Application Documents API
  slug: personio-application-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-application-documents-api-openapi.yml
- filename: personio-attendances-api-openapi.yml
  format: yaml
  label: Personio Attendances API
  slug: personio-attendances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-attendances-api-openapi.yml
- filename: personio-custom-reports-api-openapi.yml
  format: yaml
  label: Personio Custom Reports API
  slug: personio-custom-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-custom-reports-api-openapi.yml
- filename: personio-deprecated-applicant-api-openapi.yml
  format: yaml
  label: Personio [DEPRECATED] Applicant API
  slug: personio-deprecated-applicant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-deprecated-applicant-api-openapi.yml
- filename: personio-documents-api-openapi.yml
  format: yaml
  label: Personio Documents API
  slug: personio-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-documents-api-openapi.yml
- filename: personio-employees-api-openapi.yml
  format: yaml
  label: Personio Employees API
  slug: personio-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-employees-api-openapi.yml
- filename: personio-xml-api-openapi.yml
  format: yaml
  label: Personio XML API
  slug: personio-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/personio/openapi/personio-xml-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: personio.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - miro
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: personio.de
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - stripe
hosts:
- cert_expires: Mar  2 15:44:23 2027 GMT
  host: www.personio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 21:35:25 2027 GMT
  host: developer.personio.de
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
- cert_expires: Jun  2 15:26:42 2027 GMT
  host: api.personio.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Personio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Personio, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Personio
provider_slug: personio
slug: personio-domain-security
source_filename: personio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.personio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 15:44:23 2027 GMT\n  hsts: null\n- host: developer.personio.de\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:35:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.personio.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 15:26:42 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: personio.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: personio.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/personio/security/personio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Human Resources
- HRIS
- Recruiting
- Applicant Tracking
- Absence Management
- Time Tracking
- Europe HR
---
