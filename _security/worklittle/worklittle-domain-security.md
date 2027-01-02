---
api_specs:
- filename: worklittle-job-boards-api-openapi.yml
  format: yaml
  label: Worklittle Job Boards API
  slug: worklittle-job-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-job-boards-api-openapi.yml
- filename: worklittle-jobs-api-openapi.yml
  format: yaml
  label: Worklittle Jobs API
  slug: worklittle-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-jobs-api-openapi.yml
- filename: worklittle-agent-documents-api-openapi.yml
  format: yaml
  label: Worklittle Agent Documents API
  slug: worklittle-agent-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-agent-documents-api-openapi.yml
- filename: worklittle-apply-api-openapi.yml
  format: yaml
  label: Worklittle Apply API
  slug: worklittle-apply-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-apply-api-openapi.yml
- filename: worklittle-attendance-api-openapi.yml
  format: yaml
  label: Worklittle Attendance API
  slug: worklittle-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-attendance-api-openapi.yml
- filename: worklittle-billing-api-openapi.yml
  format: yaml
  label: Worklittle Billing API
  slug: worklittle-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-billing-api-openapi.yml
- filename: worklittle-candidates-api-openapi.yml
  format: yaml
  label: Worklittle Candidates API
  slug: worklittle-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-candidates-api-openapi.yml
- filename: worklittle-documents-api-openapi.yml
  format: yaml
  label: Worklittle Documents API
  slug: worklittle-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-documents-api-openapi.yml
- filename: worklittle-email-offers-api-openapi.yml
  format: yaml
  label: Worklittle Email Offers API
  slug: worklittle-email-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-email-offers-api-openapi.yml
- filename: worklittle-employees-api-openapi.yml
  format: yaml
  label: Worklittle Employees API
  slug: worklittle-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-employees-api-openapi.yml
- filename: worklittle-employer-jobs-api-openapi.yml
  format: yaml
  label: Worklittle Employer Jobs API
  slug: worklittle-employer-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-employer-jobs-api-openapi.yml
- filename: worklittle-job-listings-api-openapi.yml
  format: yaml
  label: Worklittle Job Listings API
  slug: worklittle-job-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-job-listings-api-openapi.yml
- filename: worklittle-organization-api-openapi.yml
  format: yaml
  label: Worklittle Organization API
  slug: worklittle-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-organization-api-openapi.yml
- filename: worklittle-surveys-api-openapi.yml
  format: yaml
  label: Worklittle Surveys API
  slug: worklittle-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-surveys-api-openapi.yml
- filename: worklittle-webhooks-api-openapi.yml
  format: yaml
  label: Worklittle Webhooks API
  slug: worklittle-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-webhooks-api-openapi.yml
- filename: worklittle-people-api-openapi.yml
  format: yaml
  label: Worklittle People API
  slug: worklittle-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/worklittle/openapi/worklittle-people-api-openapi.yml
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
  domain: worklittle.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 23:28:07 2027 GMT
  host: worklittle.com
  hsts: false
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
- cert_expires: Feb 19 02:47:24 2027 GMT
  host: docs.worklittle.com
  hsts: false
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
- cert_expires: Feb 19 03:40:37 2027 GMT
  host: api.worklittle.com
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
name: Worklittle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Worklittle, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Worklittle
provider_slug: worklittle
slug: worklittle-domain-security
source_filename: worklittle-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: worklittle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:28:07 2027 GMT\n  hsts: false\n- host: docs.worklittle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 02:47:24 2027 GMT\n  hsts: false\n- host: api.worklittle.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 03:40:37 2027 GMT\n  hsts: null\ndomains:\n- domain: worklittle.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n\
  \  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/worklittle/security/worklittle-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Job Search
- Applicant Tracking
- Recruiting
- Workforce Intelligence
- Job Board
- Webhook
- MCP
---
