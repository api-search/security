---
api_specs:
- filename: recvue-authentication-api-openapi.yml
  format: yaml
  label: RecVue Authentication API
  slug: recvue-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recvue/openapi/recvue-authentication-api-openapi.yml
- filename: recvue-billing-api-openapi.yml
  format: yaml
  label: RecVue Billing API
  slug: recvue-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recvue/openapi/recvue-billing-api-openapi.yml
- filename: recvue-billing-schedules-api-openapi.yml
  format: yaml
  label: RecVue Billing Schedules API
  slug: recvue-billing-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recvue/openapi/recvue-billing-schedules-api-openapi.yml
- filename: recvue-customers-api-openapi.yml
  format: yaml
  label: RecVue Customers API
  slug: recvue-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recvue/openapi/recvue-customers-api-openapi.yml
- filename: recvue-invoices-api-openapi.yml
  format: yaml
  label: RecVue Invoices API
  slug: recvue-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recvue/openapi/recvue-invoices-api-openapi.yml
- filename: recvue-orders-api-openapi.yml
  format: yaml
  label: RecVue Orders API
  slug: recvue-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recvue/openapi/recvue-orders-api-openapi.yml
- filename: recvue-pricing-api-openapi.yml
  format: yaml
  label: RecVue Pricing API
  slug: recvue-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recvue/openapi/recvue-pricing-api-openapi.yml
- filename: recvue-programs-api-openapi.yml
  format: yaml
  label: RecVue Programs API
  slug: recvue-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recvue/openapi/recvue-programs-api-openapi.yml
- filename: recvue-revenue-recognition-api-openapi.yml
  format: yaml
  label: RecVue Revenue Recognition API
  slug: recvue-revenue-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recvue/openapi/recvue-revenue-recognition-api-openapi.yml
- filename: recvue-usage-api-openapi.yml
  format: yaml
  label: RecVue Usage API
  slug: recvue-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recvue/openapi/recvue-usage-api-openapi.yml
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
  domain: recvue.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb  8 14:08:31 2027 GMT
  host: www.recvue.com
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
- cert_expires: Jan 30 09:34:14 2027 GMT
  host: developer.recvue.com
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
- host: api.recvue.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RecVue Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RecVue, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RecVue
provider_slug: recvue
slug: recvue-domain-security
source_filename: recvue-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.recvue.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 14:08:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.recvue.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 09:34:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.recvue.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: recvue.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n\
  \  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recvue/security/recvue-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Revenue Recognition
- ASC 606
- Billing
- Order-to-Cash
- Revenue Management
- Usage-Based Billing
- Partner Settlements
- IFRS 15
- Subscription Billing
- Enterprise
---
