---
api_specs:
- filename: loop-artifacts-api-openapi.yml
  format: yaml
  label: Loop Artifacts API
  slug: loop-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-artifacts-api-openapi.yml
- filename: loop-artifacts-schema-validated-api-openapi.yml
  format: yaml
  label: Loop Artifacts Schema Validated API
  slug: loop-artifacts-schema-validated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-artifacts-schema-validated-api-openapi.yml
- filename: loop-business-exceptions-api-openapi.yml
  format: yaml
  label: Loop Business Exceptions API
  slug: loop-business-exceptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-business-exceptions-api-openapi.yml
- filename: loop-factoring-relationships-api-openapi.yml
  format: yaml
  label: Loop Factoring Relationships API
  slug: loop-factoring-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-factoring-relationships-api-openapi.yml
- filename: loop-invoicing-relationships-api-openapi.yml
  format: yaml
  label: Loop Invoicing Relationships API
  slug: loop-invoicing-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-invoicing-relationships-api-openapi.yml
- filename: loop-onboarding-api-loop-com-api-openapi.yml
  format: yaml
  label: Loop Onboarding.api.loop.com API
  slug: loop-onboarding-api-loop-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-onboarding-api-loop-com-api-openapi.yml
- filename: loop-organizations-api-openapi.yml
  format: yaml
  label: Loop Organizations API
  slug: loop-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-organizations-api-openapi.yml
- filename: loop-payable-allocations-api-openapi.yml
  format: yaml
  label: Loop Payable Allocations API
  slug: loop-payable-allocations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-payable-allocations-api-openapi.yml
- filename: loop-payable-invoice-reviews-api-openapi.yml
  format: yaml
  label: Loop Payable Invoice Reviews API
  slug: loop-payable-invoice-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-payable-invoice-reviews-api-openapi.yml
- filename: loop-payable-invoices-api-openapi.yml
  format: yaml
  label: Loop Payable Invoices API
  slug: loop-payable-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-payable-invoices-api-openapi.yml
- filename: loop-payments-api-openapi.yml
  format: yaml
  label: Loop Payments API
  slug: loop-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-payments-api-openapi.yml
- filename: loop-ping-api-openapi.yml
  format: yaml
  label: Loop Ping API
  slug: loop-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-ping-api-openapi.yml
- filename: loop-receivable-invoices-api-openapi.yml
  format: yaml
  label: Loop Receivable Invoices API
  slug: loop-receivable-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-receivable-invoices-api-openapi.yml
- filename: loop-shipment-jobs-api-openapi.yml
  format: yaml
  label: Loop Shipment Jobs API
  slug: loop-shipment-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loop/openapi/loop-shipment-jobs-api-openapi.yml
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
  domain: loop.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - slack
hosts:
- cert_expires: Mar  9 14:54:46 2027 GMT
  host: loop.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 13:12:57 2027 GMT
  host: docs.loop.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 23:59:59 2027 GMT
  host: api.loop.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Loop Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loop, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Loop
provider_slug: loop
slug: loop-domain-security
source_filename: loop-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loop.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 14:54:46 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.loop.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 13:12:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.loop.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: loop.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loop/security/loop-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Logistics
- Supply Chain
- Freight
- Freight Audit
- Payments
- Transportation
- Artificial Intelligence
- Data Platform
---
