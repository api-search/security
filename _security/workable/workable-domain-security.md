---
api_specs:
- filename: workable-accounts-api-openapi.yml
  format: yaml
  label: Workable Accounts API
  slug: workable-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-accounts-api-openapi.yml
- filename: workable-candidates-api-openapi.yml
  format: yaml
  label: Workable Candidates API
  slug: workable-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-candidates-api-openapi.yml
- filename: workable-departments-api-openapi.yml
  format: yaml
  label: Workable Departments API
  slug: workable-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-departments-api-openapi.yml
- filename: workable-employees-api-openapi.yml
  format: yaml
  label: Workable Employees API
  slug: workable-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-employees-api-openapi.yml
- filename: workable-events-api-openapi.yml
  format: yaml
  label: Workable Events API
  slug: workable-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-events-api-openapi.yml
- filename: workable-jobs-api-openapi.yml
  format: yaml
  label: Workable Jobs API
  slug: workable-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-jobs-api-openapi.yml
- filename: workable-members-api-openapi.yml
  format: yaml
  label: Workable Members API
  slug: workable-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-members-api-openapi.yml
- filename: workable-offers-api-openapi.yml
  format: yaml
  label: Workable Offers API
  slug: workable-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-offers-api-openapi.yml
- filename: workable-recruiters-api-openapi.yml
  format: yaml
  label: Workable Recruiters API
  slug: workable-recruiters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-recruiters-api-openapi.yml
- filename: workable-requisitions-api-openapi.yml
  format: yaml
  label: Workable Requisitions API
  slug: workable-requisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-requisitions-api-openapi.yml
- filename: workable-stages-api-openapi.yml
  format: yaml
  label: Workable Stages API
  slug: workable-stages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-stages-api-openapi.yml
- filename: workable-subscriptions-api-openapi.yml
  format: yaml
  label: Workable Subscriptions API
  slug: workable-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-subscriptions-api-openapi.yml
- filename: workable-custom-attributes-api-openapi.yml
  format: yaml
  label: Workable Custom Attributes API
  slug: workable-custom-attributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-custom-attributes-api-openapi.yml
- filename: workable-review-cycles-api-openapi.yml
  format: yaml
  label: Workable Review Cycles API
  slug: workable-review-cycles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-review-cycles-api-openapi.yml
- filename: workable-time-off-api-openapi.yml
  format: yaml
  label: Workable Time Off API
  slug: workable-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-time-off-api-openapi.yml
- filename: workable-time-tracking-api-openapi.yml
  format: yaml
  label: Workable Time Tracking API
  slug: workable-time-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workable/openapi/workable-time-tracking-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 iodef "mailto:security-transparency-logs@workable.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: workable.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - globalsign
  - google
  - microsoft
  - openai
hosts:
- cert_expires: Jan 31 21:15:42 2027 GMT
  host: www.workable.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Workable Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workable, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Workable
provider_slug: workable
slug: workable-domain-security
source_filename: workable-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.workable.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 21:15:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: workable.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  - 0 iodef \"mailto:security-transparency-logs@workable.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workable/security/workable-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Human Resources
- Applicant Tracking
- Recruiting
- Sourcing
- Video Interviews
- Assessment
- Software-as-a-Service
---
