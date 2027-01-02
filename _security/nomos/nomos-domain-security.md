---
api_specs:
- filename: nomos-authentication-api-openapi.yml
  format: yaml
  label: Nomos Authentication API
  slug: nomos-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-authentication-api-openapi.yml
- filename: nomos-customers-api-openapi.yml
  format: yaml
  label: Nomos Customers API
  slug: nomos-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-customers-api-openapi.yml
- filename: nomos-events-api-openapi.yml
  format: yaml
  label: Nomos Events API
  slug: nomos-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-events-api-openapi.yml
- filename: nomos-grid-fee-reductions-api-openapi.yml
  format: yaml
  label: Nomos Grid Fee Reductions API
  slug: nomos-grid-fee-reductions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-grid-fee-reductions-api-openapi.yml
- filename: nomos-invoices-api-openapi.yml
  format: yaml
  label: Nomos Invoices API
  slug: nomos-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-invoices-api-openapi.yml
- filename: nomos-leads-api-openapi.yml
  format: yaml
  label: Nomos Leads API
  slug: nomos-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-leads-api-openapi.yml
- filename: nomos-market-partners-api-openapi.yml
  format: yaml
  label: Nomos Market Partners API
  slug: nomos-market-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-market-partners-api-openapi.yml
- filename: nomos-plans-api-openapi.yml
  format: yaml
  label: Nomos Plans API
  slug: nomos-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-plans-api-openapi.yml
- filename: nomos-prices-api-openapi.yml
  format: yaml
  label: Nomos Prices API
  slug: nomos-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-prices-api-openapi.yml
- filename: nomos-smart-meter-orders-api-openapi.yml
  format: yaml
  label: Nomos Smart Meter Orders API
  slug: nomos-smart-meter-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-smart-meter-orders-api-openapi.yml
- filename: nomos-subscriptions-api-openapi.yml
  format: yaml
  label: Nomos Subscriptions API
  slug: nomos-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-subscriptions-api-openapi.yml
- filename: nomos-usage-api-openapi.yml
  format: yaml
  label: Nomos Usage API
  slug: nomos-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nomos/openapi/nomos-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nomos.energy
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 17 10:02:11 2027 GMT
  host: www.nomos.energy
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 17 10:02:11 2027 GMT
  host: docs.nomos.energy
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 11:51:02 2027 GMT
  host: api.nomos.energy
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Nomos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nomos, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nomos
provider_slug: nomos
slug: nomos-domain-security
source_filename: nomos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nomos.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 10:02:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.nomos.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 10:02:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.nomos.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 11:51:02 2027 GMT\n  hsts: false\ndomains:\n- domain: nomos.energy\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nomos/security/nomos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Energy
- Electricity
- Utilities
- Embedded Finance
- Dynamic Pricing
- Billing
- Metering
- Smart Meter
- Germany
- OAuth
- Webhook
- Authentication
---
