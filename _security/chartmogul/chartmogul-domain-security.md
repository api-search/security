---
api_specs:
- filename: chartmogul-asyncapi.yml
  format: yaml
  label: ChartMogul Webhooks
  slug: webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/chartmogul/refs/heads/main/openapi/chartmogul-asyncapi.yml
- filename: chartmogul-account-api-openapi.yml
  format: yaml
  label: ChartMogul Account API
  slug: chartmogul-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartmogul/openapi/chartmogul-account-api-openapi.yml
- filename: chartmogul-customers-api-openapi.yml
  format: yaml
  label: ChartMogul Customers API
  slug: chartmogul-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartmogul/openapi/chartmogul-customers-api-openapi.yml
- filename: chartmogul-invoices-api-openapi.yml
  format: yaml
  label: ChartMogul Invoices API
  slug: chartmogul-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartmogul/openapi/chartmogul-invoices-api-openapi.yml
- filename: chartmogul-metrics-api-openapi.yml
  format: yaml
  label: ChartMogul Metrics API
  slug: chartmogul-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartmogul/openapi/chartmogul-metrics-api-openapi.yml
- filename: chartmogul-plans-api-openapi.yml
  format: yaml
  label: ChartMogul Plans API
  slug: chartmogul-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartmogul/openapi/chartmogul-plans-api-openapi.yml
- filename: chartmogul-subscriptions-api-openapi.yml
  format: yaml
  label: ChartMogul Subscriptions API
  slug: chartmogul-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chartmogul/openapi/chartmogul-subscriptions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: chartmogul.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - hubspot
  - microsoft
  - openai
hosts:
- cert_expires: Apr 13 23:59:59 2027 GMT
  host: chartmogul.com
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
- cert_expires: Feb  3 18:34:54 2027 GMT
  host: dev.chartmogul.com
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
- cert_expires: May  6 23:59:59 2027 GMT
  host: api.chartmogul.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ChartMogul Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ChartMogul, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ChartMogul
provider_slug: chartmogul
slug: chartmogul-domain-security
source_filename: chartmogul-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chartmogul.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 13 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: dev.chartmogul.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 18:34:54 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.chartmogul.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: chartmogul.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issuewild \"ssl.com\"\n  -\
  \ 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - hubspot\n  - microsoft\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chartmogul/security/chartmogul-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Subscription Analytics
- SaaS Metrics
- Revenue Analytics
- MRR
- Churn
- Cohorts
- Billing
---
