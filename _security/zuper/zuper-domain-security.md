---
api_specs:
- filename: zuper-assets-api-openapi.yml
  format: yaml
  label: Zuper Assets API
  slug: zuper-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-assets-api-openapi.yml
- filename: zuper-authentication-api-openapi.yml
  format: yaml
  label: Zuper Authentication API
  slug: zuper-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-authentication-api-openapi.yml
- filename: zuper-customers-api-openapi.yml
  format: yaml
  label: Zuper Customers API
  slug: zuper-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-customers-api-openapi.yml
- filename: zuper-invoices-api-openapi.yml
  format: yaml
  label: Zuper Invoices API
  slug: zuper-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-invoices-api-openapi.yml
- filename: zuper-jobs-api-openapi.yml
  format: yaml
  label: Zuper Jobs API
  slug: zuper-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-jobs-api-openapi.yml
- filename: zuper-organizations-api-openapi.yml
  format: yaml
  label: Zuper Organizations API
  slug: zuper-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-organizations-api-openapi.yml
- filename: zuper-projects-api-openapi.yml
  format: yaml
  label: Zuper Projects API
  slug: zuper-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-projects-api-openapi.yml
- filename: zuper-properties-api-openapi.yml
  format: yaml
  label: Zuper Properties API
  slug: zuper-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-properties-api-openapi.yml
- filename: zuper-purchase-orders-api-openapi.yml
  format: yaml
  label: Zuper Purchase Orders API
  slug: zuper-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-purchase-orders-api-openapi.yml
- filename: zuper-teams-api-openapi.yml
  format: yaml
  label: Zuper Teams API
  slug: zuper-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-teams-api-openapi.yml
- filename: zuper-timesheets-api-openapi.yml
  format: yaml
  label: Zuper Timesheets API
  slug: zuper-timesheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-timesheets-api-openapi.yml
- filename: zuper-users-api-openapi.yml
  format: yaml
  label: Zuper Users API
  slug: zuper-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-users-api-openapi.yml
- filename: zuper-vendors-api-openapi.yml
  format: yaml
  label: Zuper Vendors API
  slug: zuper-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-vendors-api-openapi.yml
- filename: zuper-webhooks-api-openapi.yml
  format: yaml
  label: Zuper Webhooks API
  slug: zuper-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuper/openapi/zuper-webhooks-api-openapi.yml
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
  domain: zuper.co
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: zuperpro.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
hosts:
- cert_expires: Feb  8 03:57:31 2027 GMT
  host: www.zuper.co
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  2 07:25:53 2027 GMT
  host: developers.zuper.co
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
- cert_expires: Mar  1 19:55:24 2027 GMT
  host: accounts.zuperpro.com
  hsts: false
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
name: Zuper Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zuper, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Zuper
provider_slug: zuper
slug: zuper-domain-security
source_filename: zuper-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.zuper.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 03:57:31 2027 GMT\n  hsts: false\n- host: developers.zuper.co\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 07:25:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: accounts.zuperpro.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:55:24 2027 GMT\n  hsts: false\ndomains:\n- domain: zuper.co\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n\
  \  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: zuperpro.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - hubspot\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zuper/security/zuper-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Field Service Management
- Scheduling
- Dispatching
- Invoicing
- Timesheets
- Asset Management
- Work Orders
- Customer Management
- Inventory
- Project
---
