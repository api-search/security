---
api_specs:
- filename: acculynx-acculynxcommon-api-openapi.yml
  format: yaml
  label: AccuLynx Accu Lynx Common API
  slug: acculynx-acculynxcommon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-acculynxcommon-api-openapi.yml
- filename: acculynx-calendar-api-openapi.yml
  format: yaml
  label: AccuLynx Calendar API
  slug: acculynx-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-calendar-api-openapi.yml
- filename: acculynx-company-api-openapi.yml
  format: yaml
  label: AccuLynx Company API
  slug: acculynx-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-company-api-openapi.yml
- filename: acculynx-contacts-api-openapi.yml
  format: yaml
  label: AccuLynx Contacts API
  slug: acculynx-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-contacts-api-openapi.yml
- filename: acculynx-diagnostics-api-openapi.yml
  format: yaml
  label: AccuLynx Diagnostics API
  slug: acculynx-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-diagnostics-api-openapi.yml
- filename: acculynx-estimates-api-openapi.yml
  format: yaml
  label: AccuLynx Estimates API
  slug: acculynx-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-estimates-api-openapi.yml
- filename: acculynx-financials-api-openapi.yml
  format: yaml
  label: AccuLynx Financials API
  slug: acculynx-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-financials-api-openapi.yml
- filename: acculynx-invoices-api-openapi.yml
  format: yaml
  label: AccuLynx Invoices API
  slug: acculynx-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-invoices-api-openapi.yml
- filename: acculynx-jobs-api-openapi.yml
  format: yaml
  label: AccuLynx Jobs API
  slug: acculynx-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-jobs-api-openapi.yml
- filename: acculynx-leads-api-openapi.yml
  format: yaml
  label: AccuLynx Leads API
  slug: acculynx-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-leads-api-openapi.yml
- filename: acculynx-reports-api-openapi.yml
  format: yaml
  label: AccuLynx Reports API
  slug: acculynx-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-reports-api-openapi.yml
- filename: acculynx-subscriptions-api-openapi.yml
  format: yaml
  label: AccuLynx Subscriptions API
  slug: acculynx-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-subscriptions-api-openapi.yml
- filename: acculynx-supplements-api-openapi.yml
  format: yaml
  label: AccuLynx Supplements API
  slug: acculynx-supplements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-supplements-api-openapi.yml
- filename: acculynx-topics-api-openapi.yml
  format: yaml
  label: AccuLynx Topics API
  slug: acculynx-topics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-topics-api-openapi.yml
- filename: acculynx-users-api-openapi.yml
  format: yaml
  label: AccuLynx Users API
  slug: acculynx-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-users-api-openapi.yml
- filename: acculynx-webhooks-api-api-openapi.yml
  format: yaml
  label: AccuLynx Webhooks API
  slug: acculynx-webhooks-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acculynx/openapi/acculynx-webhooks-api-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: acculynx.com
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
  - facebook
  - google
  - hubspot
  - microsoft
  - slack
  - stripe
hosts:
- cert_expires: Feb  5 07:48:04 2027 GMT
  host: acculynx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan  9 10:21:58 2027 GMT
  host: api.acculynx.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AccuLynx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AccuLynx, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AccuLynx
provider_slug: acculynx
slug: acculynx-domain-security
source_filename: acculynx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acculynx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:48:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.acculynx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 10:21:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: acculynx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - hubspot\n  - microsoft\n  - slack\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acculynx/security/acculynx-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Roofing
- CRM
- Software-as-a-Service
- Construction
---
