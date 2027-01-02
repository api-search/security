---
api_specs:
- filename: timelodge-com-approvals-api-openapi.yml
  format: yaml
  label: TimeLodge Approvals API
  slug: timelodge-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-approvals-api-openapi.yml
- filename: timelodge-com-clients-api-openapi.yml
  format: yaml
  label: TimeLodge Clients API
  slug: timelodge-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-clients-api-openapi.yml
- filename: timelodge-com-estimates-api-openapi.yml
  format: yaml
  label: TimeLodge Estimates API
  slug: timelodge-com-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-estimates-api-openapi.yml
- filename: timelodge-com-expenses-api-openapi.yml
  format: yaml
  label: TimeLodge Expenses API
  slug: timelodge-com-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-expenses-api-openapi.yml
- filename: timelodge-com-getting-started-api-openapi.yml
  format: yaml
  label: TimeLodge Getting started API
  slug: timelodge-com-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-getting-started-api-openapi.yml
- filename: timelodge-com-invoices-api-openapi.yml
  format: yaml
  label: TimeLodge Invoices API
  slug: timelodge-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-invoices-api-openapi.yml
- filename: timelodge-com-payments-api-openapi.yml
  format: yaml
  label: TimeLodge Payments API
  slug: timelodge-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-payments-api-openapi.yml
- filename: timelodge-com-people-api-openapi.yml
  format: yaml
  label: TimeLodge People API
  slug: timelodge-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-people-api-openapi.yml
- filename: timelodge-com-projects-api-openapi.yml
  format: yaml
  label: TimeLodge Projects API
  slug: timelodge-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-projects-api-openapi.yml
- filename: timelodge-com-tasks-api-openapi.yml
  format: yaml
  label: TimeLodge Tasks API
  slug: timelodge-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-tasks-api-openapi.yml
- filename: timelodge-com-time-entries-api-openapi.yml
  format: yaml
  label: TimeLodge Time Entries API
  slug: timelodge-com-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-time-entries-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: timelodge.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 07:43:20 2027 GMT
  host: timelodge.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TimeLodge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TimeLodge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: TimeLodge
provider_slug: timelodge-com
slug: timelodge-com-domain-security
source_filename: timelodge-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: timelodge.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 07:43:20 2027 GMT\n  hsts: false\ndomains:\n- domain: timelodge.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/timelodge-com/security/timelodge-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Time Tracking
- Invoicing
- Payments
- Freelancers
- Small Business
---
