---
api_specs:
- filename: phenom-applicants-api-openapi.yml
  format: yaml
  label: Phenom Applicants API
  slug: phenom-applicants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-applicants-api-openapi.yml
- filename: phenom-applications-api-openapi.yml
  format: yaml
  label: Phenom Applications API
  slug: phenom-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-applications-api-openapi.yml
- filename: phenom-candidates-api-openapi.yml
  format: yaml
  label: Phenom Candidates API
  slug: phenom-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-candidates-api-openapi.yml
- filename: phenom-jobs-api-openapi.yml
  format: yaml
  label: Phenom Jobs API
  slug: phenom-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-jobs-api-openapi.yml
- filename: phenom-onboarding-api-openapi.yml
  format: yaml
  label: Phenom Onboarding API
  slug: phenom-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-onboarding-api-openapi.yml
- filename: phenom-parsers-api-openapi.yml
  format: yaml
  label: Phenom Parsers API
  slug: phenom-parsers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-parsers-api-openapi.yml
- filename: phenom-prediction-api-openapi.yml
  format: yaml
  label: Phenom Prediction API
  slug: phenom-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-prediction-api-openapi.yml
- filename: phenom-tags-api-openapi.yml
  format: yaml
  label: Phenom Tags API
  slug: phenom-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-tags-api-openapi.yml
- filename: phenom-user-management-api-openapi.yml
  format: yaml
  label: Phenom User Management API
  slug: phenom-user-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phenom/openapi/phenom-user-management-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: phenom.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - google
  - microsoft
  - miro
  - slack
  - twilio
  - zoom
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: phenompro.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Jul  3 00:27:09 2027 GMT
  host: www.phenom.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: developer.phenom.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: api-qa.phenompro.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Phenom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phenom, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Phenom
provider_slug: phenom
slug: phenom-domain-security
source_filename: phenom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.phenom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jul  3 00:27:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.phenom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: false\n- host: api-qa.phenompro.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: phenom.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - slack\n  - twilio\n  - zoom\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: phenompro.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phenom/security/phenom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Human Resources
- Talent Experience
- Recruiting
- Applicant Tracking
- Candidate Experience
- Onboarding
- SCIM
- Resume Parsing
- Skills
- Artificial Intelligence
---
