---
api_specs:
- filename: roadsync-authenticated-api-openapi.yml
  format: yaml
  label: Roadsync Authenticated API
  slug: roadsync-authenticated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-authenticated-api-openapi.yml
- filename: roadsync-brokers-api-openapi.yml
  format: yaml
  label: Roadsync Brokers API
  slug: roadsync-brokers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-brokers-api-openapi.yml
- filename: roadsync-department-api-openapi.yml
  format: yaml
  label: Roadsync Department API
  slug: roadsync-department-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-department-api-openapi.yml
- filename: roadsync-directory-api-openapi.yml
  format: yaml
  label: Roadsync Directory API
  slug: roadsync-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-directory-api-openapi.yml
- filename: roadsync-eta-api-openapi.yml
  format: yaml
  label: Roadsync Eta API
  slug: roadsync-eta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-eta-api-openapi.yml
- filename: roadsync-funding-sources-api-openapi.yml
  format: yaml
  label: Roadsync funding sources API
  slug: roadsync-funding-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-funding-sources-api-openapi.yml
- filename: roadsync-invoice-api-openapi.yml
  format: yaml
  label: Roadsync Invoice API
  slug: roadsync-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-invoice-api-openapi.yml
- filename: roadsync-loads-api-openapi.yml
  format: yaml
  label: Roadsync Loads API
  slug: roadsync-loads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-loads-api-openapi.yml
- filename: roadsync-location-api-openapi.yml
  format: yaml
  label: Roadsync Location API
  slug: roadsync-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-location-api-openapi.yml
- filename: roadsync-payables-api-openapi.yml
  format: yaml
  label: Roadsync Payables API
  slug: roadsync-payables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-payables-api-openapi.yml
- filename: roadsync-payees-api-openapi.yml
  format: yaml
  label: Roadsync Payees API
  slug: roadsync-payees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-payees-api-openapi.yml
- filename: roadsync-payment-api-openapi.yml
  format: yaml
  label: Roadsync Payment API
  slug: roadsync-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-payment-api-openapi.yml
- filename: roadsync-ping-api-openapi.yml
  format: yaml
  label: Roadsync Ping API
  slug: roadsync-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-ping-api-openapi.yml
- filename: roadsync-product-api-openapi.yml
  format: yaml
  label: Roadsync Product API
  slug: roadsync-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-product-api-openapi.yml
- filename: roadsync-shift-api-openapi.yml
  format: yaml
  label: Roadsync Shift API
  slug: roadsync-shift-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-shift-api-openapi.yml
- filename: roadsync-transactions-api-openapi.yml
  format: yaml
  label: Roadsync Transactions API
  slug: roadsync-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-transactions-api-openapi.yml
- filename: roadsync-unauthenticated-api-openapi.yml
  format: yaml
  label: Roadsync Unauthenticated API
  slug: roadsync-unauthenticated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-unauthenticated-api-openapi.yml
- filename: roadsync-work-orders-api-openapi.yml
  format: yaml
  label: Roadsync Work Orders API
  slug: roadsync-work-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roadsync/openapi/roadsync-work-orders-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: roadsync.com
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
  - google
  - microsoft
  - slack
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: roadsync.app
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 21 01:42:17 2027 GMT
  host: www.roadsync.com
  hsts: true
  hsts_max_age: 300
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 17:16:15 2027 GMT
  host: developer.roadsync.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 19 23:59:59 2027 GMT
  host: api.roadsync.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Roadsync Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roadsync, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Roadsync
provider_slug: roadsync
slug: roadsync-domain-security
source_filename: roadsync-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.roadsync.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 01:42:17 2027 GMT\n  hsts: true\n  hsts_max_age: 300\n- host: developer.roadsync.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 17:16:15 2027 GMT\n  hsts: false\n- host: api.roadsync.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: roadsync.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n- domain: roadsync.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roadsync/security/roadsync-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Financial Services
- Payments
- Logistics
- Trucking
- Invoicing
- Transportation
- Fintech
---
