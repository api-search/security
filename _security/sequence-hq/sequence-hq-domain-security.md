---
api_specs:
- filename: sequence-hq-billing-schedules-api-openapi.yml
  format: yaml
  label: Sequence Billing Schedules API
  slug: sequence-hq-billing-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequence-hq/openapi/sequence-hq-billing-schedules-api-openapi.yml
- filename: sequence-hq-customers-api-openapi.yml
  format: yaml
  label: Sequence Customers API
  slug: sequence-hq-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequence-hq/openapi/sequence-hq-customers-api-openapi.yml
- filename: sequence-hq-invoices-api-openapi.yml
  format: yaml
  label: Sequence Invoices API
  slug: sequence-hq-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequence-hq/openapi/sequence-hq-invoices-api-openapi.yml
- filename: sequence-hq-products-api-openapi.yml
  format: yaml
  label: Sequence Products API
  slug: sequence-hq-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequence-hq/openapi/sequence-hq-products-api-openapi.yml
- filename: sequence-hq-quotes-api-openapi.yml
  format: yaml
  label: Sequence Quotes API
  slug: sequence-hq-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequence-hq/openapi/sequence-hq-quotes-api-openapi.yml
- filename: sequence-hq-usage-api-openapi.yml
  format: yaml
  label: Sequence Usage API
  slug: sequence-hq-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sequence-hq/openapi/sequence-hq-usage-api-openapi.yml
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
  domain: sequencehq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - hubspot
  - openai
hosts:
- cert_expires: Mar 13 04:15:55 2027 GMT
  host: www.sequencehq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 21:01:56 2027 GMT
  host: docs.sequencehq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 12:19:57 2027 GMT
  host: eu.sequencehq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Sequence Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sequence, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Sequence
provider_slug: sequence-hq
slug: sequence-hq-domain-security
source_filename: sequence-hq-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.sequencehq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 04:15:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.sequencehq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 21:01:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: eu.sequencehq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 12:19:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sequencehq.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - hubspot\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sequence-hq/security/sequence-hq-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Billing
- Usage-Based Billing
- Revenue Recognition
- Metering
- Invoicing
- Pricing
- Revenue Orchestration
- FinOps
---
