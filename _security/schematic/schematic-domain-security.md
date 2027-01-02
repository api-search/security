---
api_specs:
- filename: schematic-accounts-api-openapi.yml
  format: yaml
  label: Schematic Accounts API
  slug: schematic-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-accounts-api-openapi.yml
- filename: schematic-billing-api-openapi.yml
  format: yaml
  label: Schematic Billing API
  slug: schematic-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-billing-api-openapi.yml
- filename: schematic-checkout-api-openapi.yml
  format: yaml
  label: Schematic Checkout API
  slug: schematic-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-checkout-api-openapi.yml
- filename: schematic-companies-api-openapi.yml
  format: yaml
  label: Schematic Companies API
  slug: schematic-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-companies-api-openapi.yml
- filename: schematic-components-api-openapi.yml
  format: yaml
  label: Schematic Components API
  slug: schematic-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-components-api-openapi.yml
- filename: schematic-componentspublic-api-openapi.yml
  format: yaml
  label: Schematic Componentspublic API
  slug: schematic-componentspublic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-componentspublic-api-openapi.yml
- filename: schematic-credits-api-openapi.yml
  format: yaml
  label: Schematic Credits API
  slug: schematic-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-credits-api-openapi.yml
- filename: schematic-entitlements-api-openapi.yml
  format: yaml
  label: Schematic Entitlements API
  slug: schematic-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-entitlements-api-openapi.yml
- filename: schematic-events-api-openapi.yml
  format: yaml
  label: Schematic Events API
  slug: schematic-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-events-api-openapi.yml
- filename: schematic-features-api-openapi.yml
  format: yaml
  label: Schematic Features API
  slug: schematic-features-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-features-api-openapi.yml
- filename: schematic-insights-api-openapi.yml
  format: yaml
  label: Schematic Insights API
  slug: schematic-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-insights-api-openapi.yml
- filename: schematic-planbundle-api-openapi.yml
  format: yaml
  label: Schematic Planbundle API
  slug: schematic-planbundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-planbundle-api-openapi.yml
- filename: schematic-plangroups-api-openapi.yml
  format: yaml
  label: Schematic Plangroups API
  slug: schematic-plangroups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-plangroups-api-openapi.yml
- filename: schematic-planmigrations-api-openapi.yml
  format: yaml
  label: Schematic Planmigrations API
  slug: schematic-planmigrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-planmigrations-api-openapi.yml
- filename: schematic-plans-api-openapi.yml
  format: yaml
  label: Schematic Plans API
  slug: schematic-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-plans-api-openapi.yml
- filename: schematic-scheduledcheckout-api-openapi.yml
  format: yaml
  label: Schematic Scheduledcheckout API
  slug: schematic-scheduledcheckout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-scheduledcheckout-api-openapi.yml
- filename: schematic-webhooks-api-openapi.yml
  format: yaml
  label: Schematic Webhooks API
  slug: schematic-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-webhooks-api-openapi.yml
- filename: schematic-access-tokens-api-openapi.yml
  format: yaml
  label: Schematic Access Tokens API
  slug: schematic-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-access-tokens-api-openapi.yml
- filename: schematic-data-exports-api-openapi.yml
  format: yaml
  label: Schematic Data Exports API
  slug: schematic-data-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-data-exports-api-openapi.yml
- filename: schematic-integrations-api-api-openapi.yml
  format: yaml
  label: Schematic Integrations API
  slug: schematic-integrations-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schematic/openapi/schematic-integrations-api-api-openapi.yml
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
  domain: schematichq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 21 22:50:24 2027 GMT
  host: schematichq.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 23:59:59 2027 GMT
  host: api.schematichq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Schematic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Schematic, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Schematic
provider_slug: schematic
slug: schematic-domain-security
source_filename: schematic-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: schematichq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 22:50:24 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.schematichq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: schematichq.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/schematic/security/schematic-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Billing
- Entitlements
- Feature Flags
- Feature Management
- FinOps
- Metering
- Pricing
- Software-as-a-Service
---
