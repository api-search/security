---
api_specs:
- filename: workiz-jobs-api-openapi.yml
  format: yaml
  label: Workiz Jobs API
  slug: workiz-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workiz/openapi/workiz-jobs-api-openapi.yml
- filename: workiz-leads-api-openapi.yml
  format: yaml
  label: Workiz Leads API
  slug: workiz-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workiz/openapi/workiz-leads-api-openapi.yml
- filename: workiz-payments-api-openapi.yml
  format: yaml
  label: Workiz Payments API
  slug: workiz-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workiz/openapi/workiz-payments-api-openapi.yml
- filename: workiz-team-api-openapi.yml
  format: yaml
  label: Workiz Team API
  slug: workiz-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workiz/openapi/workiz-team-api-openapi.yml
- filename: workiz-time-off-api-openapi.yml
  format: yaml
  label: Workiz Time Off API
  slug: workiz-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workiz/openapi/workiz-time-off-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: workiz.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - openai
  - stripe
hosts:
- cert_expires: Mar  6 12:32:04 2027 GMT
  host: www.workiz.com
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
- cert_expires: Jun 22 23:59:59 2027 GMT
  host: developer.workiz.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 09:30:30 2027 GMT
  host: api.workiz.com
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Workiz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workiz, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Workiz
provider_slug: workiz
slug: workiz-domain-security
source_filename: workiz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.workiz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 12:32:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.workiz.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 23:59:59 2027 GMT\n  hsts: false\n- host: api.workiz.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 09:30:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: workiz.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  -\
  \ openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workiz/security/workiz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Field Service Management
- Home Services
- Scheduling
- Dispatch
- CRM
- Job
- Invoicing
---
