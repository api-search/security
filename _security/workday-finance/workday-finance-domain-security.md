---
api_specs:
- filename: workday-finance-accounts-api-openapi.yml
  format: yaml
  label: Workday Finance Accounts API
  slug: workday-finance-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-finance/openapi/workday-finance-accounts-api-openapi.yml
- filename: workday-finance-cost-centers-api-openapi.yml
  format: yaml
  label: Workday Finance Cost Centers API
  slug: workday-finance-cost-centers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-finance/openapi/workday-finance-cost-centers-api-openapi.yml
- filename: workday-finance-financial-periods-api-openapi.yml
  format: yaml
  label: Workday Finance Financial Periods API
  slug: workday-finance-financial-periods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-finance/openapi/workday-finance-financial-periods-api-openapi.yml
- filename: workday-finance-journal-entries-api-openapi.yml
  format: yaml
  label: Workday Finance Journal Entries API
  slug: workday-finance-journal-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-finance/openapi/workday-finance-journal-entries-api-openapi.yml
- filename: workday-finance-purchase-orders-api-openapi.yml
  format: yaml
  label: Workday Finance Purchase Orders API
  slug: workday-finance-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-finance/openapi/workday-finance-purchase-orders-api-openapi.yml
- filename: workday-finance-requisitions-api-openapi.yml
  format: yaml
  label: Workday Finance Requisitions API
  slug: workday-finance-requisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-finance/openapi/workday-finance-requisitions-api-openapi.yml
- filename: workday-finance-supplier-invoices-api-openapi.yml
  format: yaml
  label: Workday Finance Supplier Invoices API
  slug: workday-finance-supplier-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-finance/openapi/workday-finance-supplier-invoices-api-openapi.yml
- filename: workday-finance-suppliers-api-openapi.yml
  format: yaml
  label: Workday Finance Suppliers API
  slug: workday-finance-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-finance/openapi/workday-finance-suppliers-api-openapi.yml
- filename: workday-finance-worktags-api-openapi.yml
  format: yaml
  label: Workday Finance Worktags API
  slug: workday-finance-worktags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-finance/openapi/workday-finance-worktags-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workday.com
  mta_sts: true
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - adobe
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
  - miro
  - notion
  - openai
  - slack
  - stripe
  - twilio
  - webex
hosts:
- cert_expires: Jun 29 00:09:34 2027 GMT
  host: community.workday.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.workday.com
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
- cert_expires: Mar  7 02:47:32 2027 GMT
  host: wd2-impl-services1.workday.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Workday Finance Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Workday Finance, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Workday Finance
provider_slug: workday-finance
slug: workday-finance-domain-security
source_filename: workday-finance-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: community.workday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:09:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\n- host: www.workday.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: wd2-impl-services1.workday.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 02:47:32 2027 GMT\n  hsts: null\ndomains:\n- domain: workday.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - notion\n\
  \  - openai\n  - slack\n  - stripe\n  - twilio\n  - webex\n  mx: 4\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/workday-finance/security/workday-finance-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Accounting
- Cloud
- Enterprise
- ERP
- Finance
- Financial Management
---
