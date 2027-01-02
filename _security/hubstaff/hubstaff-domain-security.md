---
api_specs:
- filename: hubstaff-activities-api-openapi.yml
  format: yaml
  label: Hubstaff Activities API
  slug: hubstaff-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-activities-api-openapi.yml
- filename: hubstaff-app-url-tracking-api-openapi.yml
  format: yaml
  label: Hubstaff App & URL Tracking API
  slug: hubstaff-app-url-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-app-url-tracking-api-openapi.yml
- filename: hubstaff-attendance-api-openapi.yml
  format: yaml
  label: Hubstaff Attendance API
  slug: hubstaff-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-attendance-api-openapi.yml
- filename: hubstaff-client-invoices-api-openapi.yml
  format: yaml
  label: Hubstaff Client Invoices API
  slug: hubstaff-client-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-client-invoices-api-openapi.yml
- filename: hubstaff-clients-api-openapi.yml
  format: yaml
  label: Hubstaff Clients API
  slug: hubstaff-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-clients-api-openapi.yml
- filename: hubstaff-invites-api-openapi.yml
  format: yaml
  label: Hubstaff Invites API
  slug: hubstaff-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-invites-api-openapi.yml
- filename: hubstaff-members-api-openapi.yml
  format: yaml
  label: Hubstaff Members API
  slug: hubstaff-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-members-api-openapi.yml
- filename: hubstaff-organizations-api-openapi.yml
  format: yaml
  label: Hubstaff Organizations API
  slug: hubstaff-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-organizations-api-openapi.yml
- filename: hubstaff-projects-api-openapi.yml
  format: yaml
  label: Hubstaff Projects API
  slug: hubstaff-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-projects-api-openapi.yml
- filename: hubstaff-screenshots-api-openapi.yml
  format: yaml
  label: Hubstaff Screenshots API
  slug: hubstaff-screenshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-screenshots-api-openapi.yml
- filename: hubstaff-tasks-api-openapi.yml
  format: yaml
  label: Hubstaff Tasks API
  slug: hubstaff-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-tasks-api-openapi.yml
- filename: hubstaff-team-payments-api-openapi.yml
  format: yaml
  label: Hubstaff Team Payments API
  slug: hubstaff-team-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-team-payments-api-openapi.yml
- filename: hubstaff-teams-api-openapi.yml
  format: yaml
  label: Hubstaff Teams API
  slug: hubstaff-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-teams-api-openapi.yml
- filename: hubstaff-time-edit-logs-api-openapi.yml
  format: yaml
  label: Hubstaff Time Edit Logs API
  slug: hubstaff-time-edit-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-time-edit-logs-api-openapi.yml
- filename: hubstaff-time-entries-api-openapi.yml
  format: yaml
  label: Hubstaff Time Entries API
  slug: hubstaff-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-time-entries-api-openapi.yml
- filename: hubstaff-time-off-api-openapi.yml
  format: yaml
  label: Hubstaff Time Off API
  slug: hubstaff-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-time-off-api-openapi.yml
- filename: hubstaff-timesheets-api-openapi.yml
  format: yaml
  label: Hubstaff Timesheets API
  slug: hubstaff-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-timesheets-api-openapi.yml
- filename: hubstaff-users-api-openapi.yml
  format: yaml
  label: Hubstaff Users API
  slug: hubstaff-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-users-api-openapi.yml
- filename: hubstaff-webhooks-api-openapi.yml
  format: yaml
  label: Hubstaff Webhooks API
  slug: hubstaff-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hubstaff/openapi/hubstaff-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "awstrust.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "godaddy.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: hubstaff.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Apr 22 16:53:09 2027 GMT
  host: hubstaff.com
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
- cert_expires: Apr 22 16:53:09 2027 GMT
  host: developer.hubstaff.com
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
- cert_expires: Apr 22 16:53:09 2027 GMT
  host: api.hubstaff.com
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
name: Hubstaff Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hubstaff, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Hubstaff
provider_slug: hubstaff
slug: hubstaff-domain-security
source_filename: hubstaff-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hubstaff.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 16:53:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.hubstaff.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 16:53:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.hubstaff.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 16:53:09 2027 GMT\n  hsts: null\ndomains:\n- domain: hubstaff.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issuewild \"awstrust.com\"\
  \n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hubstaff/security/hubstaff-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Time Tracking
- Timesheets
- Workforce Management
- Productivity
- Employee Monitoring
- Project Management
- Payroll
---
