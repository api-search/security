---
api_specs:
- filename: fueleconomy-emissions-api-openapi.yml
  format: yaml
  label: FuelEconomy.gov Emissions API
  slug: fueleconomy-emissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fueleconomy/openapi/fueleconomy-emissions-api-openapi.yml
- filename: fueleconomy-fuel-prices-api-openapi.yml
  format: yaml
  label: FuelEconomy.gov Fuel Prices API
  slug: fueleconomy-fuel-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fueleconomy/openapi/fueleconomy-fuel-prices-api-openapi.yml
- filename: fueleconomy-menus-api-openapi.yml
  format: yaml
  label: FuelEconomy.gov Menus API
  slug: fueleconomy-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fueleconomy/openapi/fueleconomy-menus-api-openapi.yml
- filename: fueleconomy-user-mpg-api-openapi.yml
  format: yaml
  label: FuelEconomy.gov User MPG API
  slug: fueleconomy-user-mpg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fueleconomy/openapi/fueleconomy-user-mpg-api-openapi.yml
- filename: fueleconomy-user-mpg-menus-api-openapi.yml
  format: yaml
  label: FuelEconomy.gov User MPG Menus API
  slug: fueleconomy-user-mpg-menus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fueleconomy/openapi/fueleconomy-user-mpg-menus-api-openapi.yml
- filename: fueleconomy-vehicles-api-openapi.yml
  format: yaml
  label: FuelEconomy.gov Vehicles API
  slug: fueleconomy-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fueleconomy/openapi/fueleconomy-vehicles-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: fueleconomy.gov
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 29 19:02:52 2027 GMT
  host: www.fueleconomy.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FuelEconomy.gov Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FuelEconomy.gov, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: FuelEconomy.gov
provider_slug: fueleconomy
slug: fueleconomy-domain-security
source_filename: fueleconomy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fueleconomy.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 19:02:52 2027 GMT\n  hsts: null\ndomains:\n- domain: fueleconomy.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fueleconomy/security/fueleconomy-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Fuel Economy
- EPA
- DOE
- Energy
- Vehicles
- Emissions
- CO2
- MPG
- Automotive
- Government
- Open Data
---
