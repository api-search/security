---
api_specs:
- filename: energy-charts-api-import-export-api-openapi.yml
  format: yaml
  label: Energy Charts API Import Export API
  slug: energy-charts-api-import-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-charts-api/openapi/energy-charts-api-import-export-api-openapi.yml
- filename: energy-charts-api-power-api-openapi.yml
  format: yaml
  label: Energy Charts API Power API
  slug: energy-charts-api-power-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-charts-api/openapi/energy-charts-api-power-api-openapi.yml
- filename: energy-charts-api-prices-api-openapi.yml
  format: yaml
  label: Energy Charts API Prices API
  slug: energy-charts-api-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-charts-api/openapi/energy-charts-api-prices-api-openapi.yml
- filename: energy-charts-api-ren-share-api-openapi.yml
  format: yaml
  label: Energy Charts API Ren Share API
  slug: energy-charts-api-ren-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-charts-api/openapi/energy-charts-api-ren-share-api-openapi.yml
- filename: energy-charts-api-energy-charts-api-api-openapi.yml
  format: yaml
  label: Energy Charts API Energy Charts API
  slug: energy-charts-api-energy-charts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-charts-api/openapi/energy-charts-api-energy-charts-api-api-openapi.yml
- filename: energy-charts-api-import-export-v2-api-openapi.yml
  format: yaml
  label: Energy Charts API import_export v2 API
  slug: energy-charts-api-import-export-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-charts-api/openapi/energy-charts-api-import-export-v2-api-openapi.yml
- filename: energy-charts-api-power-v2-api-openapi.yml
  format: yaml
  label: Energy Charts API power v2 API
  slug: energy-charts-api-power-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-charts-api/openapi/energy-charts-api-power-v2-api-openapi.yml
- filename: energy-charts-api-prices-v2-api-openapi.yml
  format: yaml
  label: Energy Charts API prices v2 API
  slug: energy-charts-api-prices-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-charts-api/openapi/energy-charts-api-prices-v2-api-openapi.yml
- filename: energy-charts-api-ren-share-v2-api-openapi.yml
  format: yaml
  label: Energy Charts API ren_share v2 API
  slug: energy-charts-api-ren-share-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/energy-charts-api/openapi/energy-charts-api-ren-share-v2-api-openapi.yml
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
  domain: energy-charts.info
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- host: www.energy-charts.info
  https: false
  https_record:
    present: false
- host: api.energy-charts.info
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Energy Charts API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Energy Charts API, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Energy Charts API
provider_slug: energy-charts-api
slug: energy-charts-api-domain-security
source_filename: energy-charts-api-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.energy-charts.info\n  https_record:\n    present: false\n  https: false\n- host: api.energy-charts.info\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: energy-charts.info\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/energy-charts-api/security/energy-charts-api-domain-security.yml
summary_line: DMARC
tags:
- Energy
- Electricity
- Renewables
- Grid
- Europe
- Power
- Pricing
- Forecast
---
