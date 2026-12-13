---
api_specs:
- filename: upgrowth-dz-activities-api-openapi.yml
  format: yaml
  label: UpGrowth Activities API
  slug: upgrowth-dz-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-activities-api-openapi.yml
- filename: upgrowth-dz-anae-api-openapi.yml
  format: yaml
  label: UpGrowth ANAE API
  slug: upgrowth-dz-anae-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-anae-api-openapi.yml
- filename: upgrowth-dz-business-rules-api-openapi.yml
  format: yaml
  label: UpGrowth Business rules API
  slug: upgrowth-dz-business-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-business-rules-api-openapi.yml
- filename: upgrowth-dz-calculators-api-openapi.yml
  format: yaml
  label: UpGrowth Calculators API
  slug: upgrowth-dz-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-calculators-api-openapi.yml
- filename: upgrowth-dz-communes-and-post-offices-api-openapi.yml
  format: yaml
  label: UpGrowth Communes and post offices API
  slug: upgrowth-dz-communes-and-post-offices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-communes-and-post-offices-api-openapi.yml
- filename: upgrowth-dz-company-creation-api-openapi.yml
  format: yaml
  label: UpGrowth Company creation API
  slug: upgrowth-dz-company-creation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-company-creation-api-openapi.yml
- filename: upgrowth-dz-countries-api-openapi.yml
  format: yaml
  label: UpGrowth Countries API
  slug: upgrowth-dz-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-countries-api-openapi.yml
- filename: upgrowth-dz-customs-tariff-api-openapi.yml
  format: yaml
  label: UpGrowth Customs tariff API
  slug: upgrowth-dz-customs-tariff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-customs-tariff-api-openapi.yml
- filename: upgrowth-dz-institutions-api-openapi.yml
  format: yaml
  label: UpGrowth Institutions API
  slug: upgrowth-dz-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-institutions-api-openapi.yml
- filename: upgrowth-dz-journal-officiel-api-openapi.yml
  format: yaml
  label: UpGrowth Journal Officiel API
  slug: upgrowth-dz-journal-officiel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-journal-officiel-api-openapi.yml
- filename: upgrowth-dz-meta-api-openapi.yml
  format: yaml
  label: UpGrowth Meta API
  slug: upgrowth-dz-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-meta-api-openapi.yml
- filename: upgrowth-dz-social-contributions-api-openapi.yml
  format: yaml
  label: UpGrowth Social contributions API
  slug: upgrowth-dz-social-contributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-social-contributions-api-openapi.yml
- filename: upgrowth-dz-tax-codes-api-openapi.yml
  format: yaml
  label: UpGrowth Tax codes API
  slug: upgrowth-dz-tax-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-tax-codes-api-openapi.yml
- filename: upgrowth-dz-tax-rates-api-openapi.yml
  format: yaml
  label: UpGrowth Tax rates API
  slug: upgrowth-dz-tax-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-tax-rates-api-openapi.yml
- filename: upgrowth-dz-wilayas-api-openapi.yml
  format: yaml
  label: UpGrowth Wilayas API
  slug: upgrowth-dz-wilayas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upgrowth-dz/openapi/upgrowth-dz-wilayas-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: upgrowth.dz
  spf: true
hosts:
- cert_expires: Jan 29 06:36:09 2027 GMT
  host: upgrowth.dz
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UpGrowth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UpGrowth, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: UpGrowth
provider_slug: upgrowth-dz
slug: upgrowth-dz-domain-security
source_filename: upgrowth-dz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: upgrowth.dz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 06:36:09 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: upgrowth.dz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/upgrowth-dz/security/upgrowth-dz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Algeria
- Entrepreneurship
- Platform
- Services
- Business
- Support
---
