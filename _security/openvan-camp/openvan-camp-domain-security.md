---
api_specs:
- filename: openvan-camp-currency-rates-api-openapi.yml
  format: yaml
  label: OpenVan.camp Currency Rates API
  slug: openvan-camp-currency-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-currency-rates-api-openapi.yml
- filename: openvan-camp-customs-api-openapi.yml
  format: yaml
  label: OpenVan.camp Customs API
  slug: openvan-camp-customs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-customs-api-openapi.yml
- filename: openvan-camp-electricity-api-openapi.yml
  format: yaml
  label: OpenVan.camp Electricity API
  slug: openvan-camp-electricity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-electricity-api-openapi.yml
- filename: openvan-camp-events-api-openapi.yml
  format: yaml
  label: OpenVan.camp Events API
  slug: openvan-camp-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-events-api-openapi.yml
- filename: openvan-camp-ferries-api-openapi.yml
  format: yaml
  label: OpenVan.camp Ferries API
  slug: openvan-camp-ferries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-ferries-api-openapi.yml
- filename: openvan-camp-fuel-prices-api-openapi.yml
  format: yaml
  label: OpenVan.camp Fuel Prices API
  slug: openvan-camp-fuel-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-fuel-prices-api-openapi.yml
- filename: openvan-camp-holidays-api-openapi.yml
  format: yaml
  label: OpenVan.camp Holidays API
  slug: openvan-camp-holidays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-holidays-api-openapi.yml
- filename: openvan-camp-license-plates-api-openapi.yml
  format: yaml
  label: OpenVan.camp License Plates API
  slug: openvan-camp-license-plates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-license-plates-api-openapi.yml
- filename: openvan-camp-roadbook-api-openapi.yml
  format: yaml
  label: OpenVan.camp Roadbook API
  slug: openvan-camp-roadbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-roadbook-api-openapi.yml
- filename: openvan-camp-stories-api-openapi.yml
  format: yaml
  label: OpenVan.camp Stories API
  slug: openvan-camp-stories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-stories-api-openapi.yml
- filename: openvan-camp-toll-roads-api-openapi.yml
  format: yaml
  label: OpenVan.camp Toll Roads API
  slug: openvan-camp-toll-roads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-toll-roads-api-openapi.yml
- filename: openvan-camp-travel-hazards-api-openapi.yml
  format: yaml
  label: OpenVan.camp Travel Hazards API
  slug: openvan-camp-travel-hazards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-travel-hazards-api-openapi.yml
- filename: openvan-camp-vanbasket-api-openapi.yml
  format: yaml
  label: OpenVan.camp Van Basket API
  slug: openvan-camp-vanbasket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-vanbasket-api-openapi.yml
- filename: openvan-camp-vansky-api-openapi.yml
  format: yaml
  label: OpenVan.camp Van Sky API
  slug: openvan-camp-vansky-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-vansky-api-openapi.yml
- filename: openvan-camp-visa-api-openapi.yml
  format: yaml
  label: OpenVan.camp Visa API
  slug: openvan-camp-visa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openvan-camp/openapi/openvan-camp-visa-api-openapi.yml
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
  domain: openvan.camp
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Mar 15 11:53:31 2027 GMT
  host: openvan.camp
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OpenVan.camp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenVan.camp, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OpenVan.camp
provider_slug: openvan-camp
slug: openvan-camp-domain-security
source_filename: openvan-camp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: openvan.camp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 15 11:53:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: openvan.camp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openvan-camp/security/openvan-camp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fuel
- Weather
- Event
- Tools
- Maps
- AI Chat
- Classifieds
- Travel Data
---
