---
api_specs:
- filename: innago-expenses-api-openapi.yml
  format: yaml
  label: Innago Expenses API
  slug: innago-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/innago/openapi/innago-expenses-api-openapi.yml
- filename: innago-external-references-api-openapi.yml
  format: yaml
  label: Innago External References API
  slug: innago-external-references-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/innago/openapi/innago-external-references-api-openapi.yml
- filename: innago-health-api-openapi.yml
  format: yaml
  label: Innago Health API
  slug: innago-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/innago/openapi/innago-health-api-openapi.yml
- filename: innago-invoices-api-openapi.yml
  format: yaml
  label: Innago Invoices API
  slug: innago-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/innago/openapi/innago-invoices-api-openapi.yml
- filename: innago-leases-api-openapi.yml
  format: yaml
  label: Innago Leases API
  slug: innago-leases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/innago/openapi/innago-leases-api-openapi.yml
- filename: innago-maintenance-api-openapi.yml
  format: yaml
  label: Innago Maintenance API
  slug: innago-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/innago/openapi/innago-maintenance-api-openapi.yml
- filename: innago-payments-api-openapi.yml
  format: yaml
  label: Innago Payments API
  slug: innago-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/innago/openapi/innago-payments-api-openapi.yml
- filename: innago-properties-api-openapi.yml
  format: yaml
  label: Innago Properties API
  slug: innago-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/innago/openapi/innago-properties-api-openapi.yml
- filename: innago-tenants-api-openapi.yml
  format: yaml
  label: Innago Tenants API
  slug: innago-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/innago/openapi/innago-tenants-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: innago.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: May  7 23:59:59 2027 GMT
  host: innago.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 17:21:37 2027 GMT
  host: docs.innago.com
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
- cert_expires: Jun 17 00:18:38 2027 GMT
  host: api-my.innago.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Innago Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Innago, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Innago
provider_slug: innago
slug: innago-domain-security
source_filename: innago-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: innago.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  7 23:59:59 2027 GMT\n  hsts: false\n- host: docs.innago.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 17:21:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-my.innago.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 17 00:18:38 2027 GMT\n  hsts: null\ndomains:\n- domain: innago.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/innago/security/innago-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Property Management
- Real Estate
- Leases
- Rent Collection
- Maintenance
- Tenants
- Invoicing
- Payments
---
