---
api_specs:
- filename: start
  format: yaml
  label: FreshBooks REST API
  slug: freshbooks-api
  spec_type: Postman
  url: https://www.freshbooks.com/api/start
- filename: freshbooks-webhooks-asyncapi.yml
  format: yaml
  label: FreshBooks Webhooks (Callbacks API)
  slug: freshbooks-webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/freshbooks/refs/heads/main/asyncapi/freshbooks-webhooks-asyncapi.yml
- filename: freshbooks-auth-api-openapi.yml
  format: yaml
  label: FreshBooks Auth API
  slug: freshbooks-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshbooks/openapi/freshbooks-auth-api-openapi.yml
- filename: freshbooks-clients-api-openapi.yml
  format: yaml
  label: FreshBooks Clients API
  slug: freshbooks-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshbooks/openapi/freshbooks-clients-api-openapi.yml
- filename: freshbooks-estimates-api-openapi.yml
  format: yaml
  label: FreshBooks Estimates API
  slug: freshbooks-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshbooks/openapi/freshbooks-estimates-api-openapi.yml
- filename: freshbooks-expenses-api-openapi.yml
  format: yaml
  label: FreshBooks Expenses API
  slug: freshbooks-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshbooks/openapi/freshbooks-expenses-api-openapi.yml
- filename: freshbooks-invoices-api-openapi.yml
  format: yaml
  label: FreshBooks Invoices API
  slug: freshbooks-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshbooks/openapi/freshbooks-invoices-api-openapi.yml
- filename: freshbooks-items-api-openapi.yml
  format: yaml
  label: FreshBooks Items API
  slug: freshbooks-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshbooks/openapi/freshbooks-items-api-openapi.yml
- filename: freshbooks-payments-api-openapi.yml
  format: yaml
  label: FreshBooks Payments API
  slug: freshbooks-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshbooks/openapi/freshbooks-payments-api-openapi.yml
- filename: freshbooks-projects-api-openapi.yml
  format: yaml
  label: FreshBooks Projects API
  slug: freshbooks-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshbooks/openapi/freshbooks-projects-api-openapi.yml
- filename: freshbooks-tasks-api-openapi.yml
  format: yaml
  label: FreshBooks Tasks API
  slug: freshbooks-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshbooks/openapi/freshbooks-tasks-api-openapi.yml
- filename: freshbooks-taxes-api-openapi.yml
  format: yaml
  label: FreshBooks Taxes API
  slug: freshbooks-taxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshbooks/openapi/freshbooks-taxes-api-openapi.yml
- filename: freshbooks-time-entries-api-openapi.yml
  format: yaml
  label: FreshBooks Time Entries API
  slug: freshbooks-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freshbooks/openapi/freshbooks-time-entries-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "digicert.com"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: freshbooks.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - facebook
  - globalsign
  - google
  - hubspot
  - microsoft
  - miro
  - openai
  - stripe
hosts:
- cert_expires: Jan 24 18:17:54 2027 GMT
  host: www.freshbooks.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 21:38:54 2027 GMT
  host: api.freshbooks.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: FreshBooks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FreshBooks, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: FreshBooks
provider_slug: freshbooks
slug: freshbooks-domain-security
source_filename: freshbooks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.freshbooks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 18:17:54 2027 GMT\n  hsts: false\n- host: api.freshbooks.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 21:38:54 2027 GMT\n  hsts: null\ndomains:\n- domain: freshbooks.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - facebook\n  - globalsign\n  - google\n  - hubspot\n  - microsoft\n  - miro\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freshbooks/security/freshbooks-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Accounting
- Invoicing
- Expense Tracking
- Time Tracking
- Small Business
- Bookkeeping
- Canada
---
