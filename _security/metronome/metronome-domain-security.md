---
api_specs:
- filename: metronome-alerts-api-openapi.yml
  format: yaml
  label: Metronome Alerts API
  slug: metronome-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-alerts-api-openapi.yml
- filename: metronome-billable-metrics-api-openapi.yml
  format: yaml
  label: Metronome Billable Metrics API
  slug: metronome-billable-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-billable-metrics-api-openapi.yml
- filename: metronome-contracts-api-openapi.yml
  format: yaml
  label: Metronome Contracts API
  slug: metronome-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-contracts-api-openapi.yml
- filename: metronome-credits-and-commits-api-openapi.yml
  format: yaml
  label: Metronome Credits and commits API
  slug: metronome-credits-and-commits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-credits-and-commits-api-openapi.yml
- filename: metronome-custom-fields-api-openapi.yml
  format: yaml
  label: Metronome Custom fields API
  slug: metronome-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-custom-fields-api-openapi.yml
- filename: metronome-customers-api-openapi.yml
  format: yaml
  label: Metronome Customers API
  slug: metronome-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-customers-api-openapi.yml
- filename: metronome-integrations-api-openapi.yml
  format: yaml
  label: Metronome Integrations API
  slug: metronome-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-integrations-api-openapi.yml
- filename: metronome-invoices-api-openapi.yml
  format: yaml
  label: Metronome Invoices API
  slug: metronome-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-invoices-api-openapi.yml
- filename: metronome-named-schedules-api-openapi.yml
  format: yaml
  label: Metronome Named schedules API
  slug: metronome-named-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-named-schedules-api-openapi.yml
- filename: metronome-notifications-api-openapi.yml
  format: yaml
  label: Metronome Notifications API
  slug: metronome-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-notifications-api-openapi.yml
- filename: metronome-packages-api-openapi.yml
  format: yaml
  label: Metronome Packages API
  slug: metronome-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-packages-api-openapi.yml
- filename: metronome-payments-api-openapi.yml
  format: yaml
  label: Metronome Payments API
  slug: metronome-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-payments-api-openapi.yml
- filename: metronome-products-api-openapi.yml
  format: yaml
  label: Metronome Products API
  slug: metronome-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-products-api-openapi.yml
- filename: metronome-rate-cards-api-openapi.yml
  format: yaml
  label: Metronome Rate cards API
  slug: metronome-rate-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-rate-cards-api-openapi.yml
- filename: metronome-security-api-openapi.yml
  format: yaml
  label: Metronome Security API
  slug: metronome-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-security-api-openapi.yml
- filename: metronome-settings-api-openapi.yml
  format: yaml
  label: Metronome Settings API
  slug: metronome-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-settings-api-openapi.yml
- filename: metronome-threshold-billing-api-openapi.yml
  format: yaml
  label: Metronome Threshold billing API
  slug: metronome-threshold-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-threshold-billing-api-openapi.yml
- filename: metronome-usage-api-openapi.yml
  format: yaml
  label: Metronome Usage API
  slug: metronome-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/metronome/openapi/metronome-usage-api-openapi.yml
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
  domain: metronome.com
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
  - notion
  - openai
  - stripe
hosts:
- cert_expires: Mar 20 23:59:59 2027 GMT
  host: metronome.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 21:29:23 2027 GMT
  host: docs.metronome.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 24 23:59:59 2027 GMT
  host: api.metronome.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Metronome Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Metronome, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Metronome
provider_slug: metronome
slug: metronome-domain-security
source_filename: metronome-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: metronome.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 20 23:59:59 2027 GMT\n  hsts: false\n- host: docs.metronome.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 21:29:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.metronome.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 24 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: metronome.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/metronome/security/metronome-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Billing
- FinOps
- Metering
- Pricing
- Usage-Based Billing
---
