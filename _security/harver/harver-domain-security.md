---
api_specs:
- filename: harver-accounts-api-openapi.yml
  format: yaml
  label: Harver Accounts API
  slug: harver-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harver/openapi/harver-accounts-api-openapi.yml
- filename: harver-applications-api-openapi.yml
  format: yaml
  label: Harver Applications API
  slug: harver-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harver/openapi/harver-applications-api-openapi.yml
- filename: harver-candidate-statuses-api-openapi.yml
  format: yaml
  label: Harver Candidate Statuses API
  slug: harver-candidate-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harver/openapi/harver-candidate-statuses-api-openapi.yml
- filename: harver-candidateapplications-api-openapi.yml
  format: yaml
  label: Harver Candidate Applications API
  slug: harver-candidateapplications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harver/openapi/harver-candidateapplications-api-openapi.yml
- filename: harver-scheduling-api-openapi.yml
  format: yaml
  label: Harver Scheduling API
  slug: harver-scheduling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harver/openapi/harver-scheduling-api-openapi.yml
- filename: harver-user-profile-api-openapi.yml
  format: yaml
  label: Harver User Profile API
  slug: harver-user-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harver/openapi/harver-user-profile-api-openapi.yml
- filename: harver-vacancies-api-openapi.yml
  format: yaml
  label: Harver Vacancies API
  slug: harver-vacancies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harver/openapi/harver-vacancies-api-openapi.yml
- filename: harver-webhook-api-openapi.yml
  format: yaml
  label: Harver Webhook API
  slug: harver-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harver/openapi/harver-webhook-api-openapi.yml
- filename: harver-oauth-api-openapi.yml
  format: yaml
  label: Harver OAUTH API
  slug: harver-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harver/openapi/harver-oauth-api-openapi.yml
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
  domain: harver.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - atlassian
  - docusign
  - google
  - microsoft
  - slack
hosts:
- cert_expires: Jan 25 06:41:49 2027 GMT
  host: harver.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 17 23:59:59 2027 GMT
  host: api.harver.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Harver Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Harver, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Harver
provider_slug: harver
slug: harver-domain-security
source_filename: harver-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: harver.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 06:41:49 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.harver.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: harver.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/harver/security/harver-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Human Resources
- Recruiting
- Hiring
- Talent Intelligence
- Pre-Employment Assessment
- Candidate Experience
- Applicant Tracking
---
