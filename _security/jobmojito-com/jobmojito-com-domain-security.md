---
api_specs:
- filename: jobmojito-com-admin-api-openapi.yml
  format: yaml
  label: JobMojito Admin API
  slug: jobmojito-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-admin-api-openapi.yml
- filename: jobmojito-com-candidates-api-openapi.yml
  format: yaml
  label: JobMojito Candidates API
  slug: jobmojito-com-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-candidates-api-openapi.yml
- filename: jobmojito-com-coaching-catalogue-api-openapi.yml
  format: yaml
  label: JobMojito Coaching catalogue API
  slug: jobmojito-com-coaching-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-coaching-catalogue-api-openapi.yml
- filename: jobmojito-com-document-requests-api-openapi.yml
  format: yaml
  label: JobMojito Document requests API
  slug: jobmojito-com-document-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-document-requests-api-openapi.yml
- filename: jobmojito-com-feedback-api-openapi.yml
  format: yaml
  label: JobMojito Feedback API
  slug: jobmojito-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-feedback-api-openapi.yml
- filename: jobmojito-com-interviews-api-openapi.yml
  format: yaml
  label: JobMojito Interviews API
  slug: jobmojito-com-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-interviews-api-openapi.yml
- filename: jobmojito-com-knowledge-base-api-openapi.yml
  format: yaml
  label: JobMojito Knowledge base API
  slug: jobmojito-com-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-knowledge-base-api-openapi.yml
- filename: jobmojito-com-positions-api-openapi.yml
  format: yaml
  label: JobMojito Positions API
  slug: jobmojito-com-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-positions-api-openapi.yml
- filename: jobmojito-com-reasons-api-openapi.yml
  format: yaml
  label: JobMojito Reasons API
  slug: jobmojito-com-reasons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-reasons-api-openapi.yml
- filename: jobmojito-com-reports-api-openapi.yml
  format: yaml
  label: JobMojito Reports API
  slug: jobmojito-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-reports-api-openapi.yml
- filename: jobmojito-com-results-api-openapi.yml
  format: yaml
  label: JobMojito Results API
  slug: jobmojito-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-results-api-openapi.yml
- filename: jobmojito-com-resume-form-verification-api-openapi.yml
  format: yaml
  label: JobMojito Resume & Form verification API
  slug: jobmojito-com-resume-form-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-resume-form-verification-api-openapi.yml
- filename: jobmojito-com-tasks-api-openapi.yml
  format: yaml
  label: JobMojito Tasks API
  slug: jobmojito-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobmojito-com/openapi/jobmojito-com-tasks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jobmojito.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb 13 20:06:45 2027 GMT
  host: jobmojito.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 20 21:14:14 2027 GMT
  host: developer.jobmojito.com
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Feb 15 18:53:05 2027 GMT
  host: cool.jobmojito.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: JobMojito Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for JobMojito, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: JobMojito
provider_slug: jobmojito-com
slug: jobmojito-com-domain-security
source_filename: jobmojito-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jobmojito.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 20:06:45 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.jobmojito.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 21:14:14 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: cool.jobmojito.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 18:53:05 2027 GMT\n  hsts: null\ndomains:\n- domain: jobmojito.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\
  \n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jobmojito-com/security/jobmojito-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Interview
- Recruiting
- Software-as-a-Service
- Hiring
---
