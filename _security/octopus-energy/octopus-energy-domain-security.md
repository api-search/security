---
api_specs:
- filename: octopus-energy-consumption-api-openapi.yml
  format: yaml
  label: Octopus Energy Consumption API
  slug: octopus-energy-consumption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-energy/openapi/octopus-energy-consumption-api-openapi.yml
- filename: octopus-energy-electricitymeterpoints-api-openapi.yml
  format: yaml
  label: Octopus Energy ElectricityMeterPoints API
  slug: octopus-energy-electricitymeterpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-energy/openapi/octopus-energy-electricitymeterpoints-api-openapi.yml
- filename: octopus-energy-electricitytariffs-api-openapi.yml
  format: yaml
  label: Octopus Energy ElectricityTariffs API
  slug: octopus-energy-electricitytariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-energy/openapi/octopus-energy-electricitytariffs-api-openapi.yml
- filename: octopus-energy-gasmeterpoints-api-openapi.yml
  format: yaml
  label: Octopus Energy GasMeterPoints API
  slug: octopus-energy-gasmeterpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-energy/openapi/octopus-energy-gasmeterpoints-api-openapi.yml
- filename: octopus-energy-gastariffs-api-openapi.yml
  format: yaml
  label: Octopus Energy GasTariffs API
  slug: octopus-energy-gastariffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-energy/openapi/octopus-energy-gastariffs-api-openapi.yml
- filename: octopus-energy-industry-api-openapi.yml
  format: yaml
  label: Octopus Energy Industry API
  slug: octopus-energy-industry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-energy/openapi/octopus-energy-industry-api-openapi.yml
- filename: octopus-energy-products-api-openapi.yml
  format: yaml
  label: Octopus Energy Products API
  slug: octopus-energy-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/octopus-energy/openapi/octopus-energy-products-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: octopus.energy
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: kraken.tech
  spf: true
hosts:
- cert_expires: Jan 20 23:12:12 2027 GMT
  host: octopus.energy
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: developer.octopus.energy
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 13 22:53:47 2027 GMT
  host: kraken.tech
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Octopus Energy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Octopus Energy, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Octopus Energy
provider_slug: octopus-energy
slug: octopus-energy-domain-security
source_filename: octopus-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: octopus.energy\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 23:12:12 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.octopus.energy\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: false\n- host: kraken.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 22:53:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: octopus.energy\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: kraken.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/octopus-energy/security/octopus-energy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Energy
- Electricity
- Gas
- Renewable Energy
- Smart Meter
- Tariffs
- Kraken
- United Kingdom
- DER
- Electric Vehicles
- Heat Pumps
- Solar
- Battery
- Utilities
---
