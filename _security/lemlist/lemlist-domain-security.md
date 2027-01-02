---
api_specs:
- filename: lemlist-campaigns-api-openapi.yml
  format: yaml
  label: lemlist Campaigns API
  slug: lemlist-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-campaigns-api-openapi.yml
- filename: lemlist-sequences-api-openapi.yml
  format: yaml
  label: lemlist Sequences API
  slug: lemlist-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-sequences-api-openapi.yml
- filename: lemlist-leads-api-openapi.yml
  format: yaml
  label: lemlist Leads API
  slug: lemlist-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-leads-api-openapi.yml
- filename: lemlist-people-database-api-openapi.yml
  format: yaml
  label: lemlist People Database API
  slug: lemlist-people-database-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-people-database-api-openapi.yml
- filename: lemlist-enrich-api-openapi.yml
  format: yaml
  label: lemlist Enrich API
  slug: lemlist-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-enrich-api-openapi.yml
- filename: lemlist-inbox-api-openapi.yml
  format: yaml
  label: lemlist Inbox API
  slug: lemlist-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-inbox-api-openapi.yml
- filename: lemlist-contacts-api-openapi.yml
  format: yaml
  label: lemlist Contacts API
  slug: lemlist-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-contacts-api-openapi.yml
- filename: lemlist-companies-api-openapi.yml
  format: yaml
  label: lemlist Companies API
  slug: lemlist-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-companies-api-openapi.yml
- filename: lemlist-signal-agents-api-openapi.yml
  format: yaml
  label: lemlist Signal Agents API
  slug: lemlist-signal-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-signal-agents-api-openapi.yml
- filename: lemlist-webhooks-api-openapi.yml
  format: yaml
  label: lemlist Webhooks API
  slug: lemlist-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-webhooks-api-openapi.yml
- filename: lemlist-unsubscribes-api-openapi.yml
  format: yaml
  label: lemlist Unsubscribes API
  slug: lemlist-unsubscribes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-unsubscribes-api-openapi.yml
- filename: lemlist-schedules-api-openapi.yml
  format: yaml
  label: lemlist Schedules API
  slug: lemlist-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-schedules-api-openapi.yml
- filename: lemlist-tasks-api-openapi.yml
  format: yaml
  label: lemlist Tasks API
  slug: lemlist-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-tasks-api-openapi.yml
- filename: lemlist-activities-api-openapi.yml
  format: yaml
  label: lemlist Activities API
  slug: lemlist-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-activities-api-openapi.yml
- filename: lemlist-team-api-openapi.yml
  format: yaml
  label: lemlist Team API
  slug: lemlist-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-team-api-openapi.yml
- filename: lemlist-users-api-openapi.yml
  format: yaml
  label: lemlist Users API
  slug: lemlist-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-users-api-openapi.yml
- filename: lemlist-email-accounts-api-openapi.yml
  format: yaml
  label: lemlist Email Accounts API
  slug: lemlist-email-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-email-accounts-api-openapi.yml
- filename: lemlist-lemwarm-api-openapi.yml
  format: yaml
  label: lemlist Lemwarm API
  slug: lemlist-lemwarm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-lemwarm-api-openapi.yml
- filename: lemlist-deliverability-alerts-api-openapi.yml
  format: yaml
  label: lemlist Deliverability Alerts API
  slug: lemlist-deliverability-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-deliverability-alerts-api-openapi.yml
- filename: lemlist-fields-api-openapi.yml
  format: yaml
  label: lemlist Fields API
  slug: lemlist-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-fields-api-openapi.yml
- filename: lemlist-stats-api-openapi.yml
  format: yaml
  label: lemlist Stats API
  slug: lemlist-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lemlist/openapi/lemlist-stats-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lemlist.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - postman
hosts:
- cert_expires: Jan 21 18:38:22 2027 GMT
  host: www.lemlist.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 07:37:41 2027 GMT
  host: developer.lemlist.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 21:12:03 2027 GMT
  host: app.lemlist.com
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
name: lemlist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for lemlist, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: lemlist
provider_slug: lemlist
slug: lemlist-domain-security
source_filename: lemlist-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lemlist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 18:38:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.lemlist.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:37:41 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.lemlist.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 21:12:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lemlist.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com;\
  \ cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lemlist/security/lemlist-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Email Outreach
- Sales Engagement
- Cold Email
- Sales Automation
- LinkedIn Outreach
- Lead Generation
- Data Enrichment
- Deliverability
- CRM
- Multi-channel Messaging
- Webhook
- MCP
- A2A
---
