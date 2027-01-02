---
api_specs:
- filename: basiq-accounts-api-openapi.yml
  format: yaml
  label: Basiq Accounts API
  slug: basiq-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-accounts-api-openapi.yml
- filename: basiq-authentication-api-openapi.yml
  format: yaml
  label: Basiq Authentication API
  slug: basiq-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-authentication-api-openapi.yml
- filename: basiq-connections-api-openapi.yml
  format: yaml
  label: Basiq Connections API
  slug: basiq-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-connections-api-openapi.yml
- filename: basiq-transactions-api-openapi.yml
  format: yaml
  label: Basiq Transactions API
  slug: basiq-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-transactions-api-openapi.yml
- filename: basiq-users-api-openapi.yml
  format: yaml
  label: Basiq Users API
  slug: basiq-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-users-api-openapi.yml
- filename: basiq-consents-api-openapi.yml
  format: yaml
  label: Basiq Consents API
  slug: basiq-consents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-consents-api-openapi.yml
- filename: basiq-jobs-api-openapi.yml
  format: yaml
  label: Basiq Jobs API
  slug: basiq-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-jobs-api-openapi.yml
- filename: basiq-affordability-api-openapi.yml
  format: yaml
  label: Basiq Affordability API
  slug: basiq-affordability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-affordability-api-openapi.yml
- filename: basiq-analytics-api-openapi.yml
  format: yaml
  label: Basiq Analytics API
  slug: basiq-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-analytics-api-openapi.yml
- filename: basiq-authlinks-api-openapi.yml
  format: yaml
  label: Basiq Auth Links API
  slug: basiq-authlinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-authlinks-api-openapi.yml
- filename: basiq-connectors-api-openapi.yml
  format: yaml
  label: Basiq Connectors API
  slug: basiq-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-connectors-api-openapi.yml
- filename: basiq-enrich-api-openapi.yml
  format: yaml
  label: Basiq Enrich API
  slug: basiq-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-enrich-api-openapi.yml
- filename: basiq-events-api-openapi.yml
  format: yaml
  label: Basiq Events API
  slug: basiq-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-events-api-openapi.yml
- filename: basiq-expenses-api-openapi.yml
  format: yaml
  label: Basiq Expenses API
  slug: basiq-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-expenses-api-openapi.yml
- filename: basiq-identities-api-openapi.yml
  format: yaml
  label: Basiq Identities API
  slug: basiq-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-identities-api-openapi.yml
- filename: basiq-income-api-openapi.yml
  format: yaml
  label: Basiq Income API
  slug: basiq-income-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-income-api-openapi.yml
- filename: basiq-insights-api-openapi.yml
  format: yaml
  label: Basiq Insights API
  slug: basiq-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-insights-api-openapi.yml
- filename: basiq-payees-api-openapi.yml
  format: yaml
  label: Basiq Payees API
  slug: basiq-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-payees-api-openapi.yml
- filename: basiq-reports-api-openapi.yml
  format: yaml
  label: Basiq Reports API
  slug: basiq-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-reports-api-openapi.yml
- filename: basiq-statements-api-openapi.yml
  format: yaml
  label: Basiq Statements API
  slug: basiq-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-statements-api-openapi.yml
- filename: basiq-webhooks-api-openapi.yml
  format: yaml
  label: Basiq Webhooks API
  slug: basiq-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basiq/openapi/basiq-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "usertrust.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: basiq.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
hosts:
- cert_expires: Mar  9 04:57:34 2027 GMT
  host: www.basiq.io
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 04:22:36 2027 GMT
  host: api.basiq.io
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
- cert_expires: Apr 26 23:59:59 2027 GMT
  host: au-api.basiq.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Basiq Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Basiq, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Basiq
provider_slug: basiq
slug: basiq-domain-security
source_filename: basiq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.basiq.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 04:57:34 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: api.basiq.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 04:22:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: au-api.basiq.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: basiq.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"usertrust.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n\
  \  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/basiq/security/basiq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Australia
- Banking
- CDR
- Financial Data
- Fintech
- Open Banking
- Transaction
- Lending
- Account Verification
---
