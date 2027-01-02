---
api_specs:
- filename: sinay-co2-emission-api-openapi.yml
  format: yaml
  label: Sinay CO2 Emission API
  slug: sinay-co2-emission-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinay/openapi/sinay-co2-emission-api-openapi.yml
- filename: sinay-eta-api-openapi.yml
  format: yaml
  label: Sinay ETA API
  slug: sinay-eta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinay/openapi/sinay-eta-api-openapi.yml
- filename: sinay-metocean-api-openapi.yml
  format: yaml
  label: Sinay Metocean API
  slug: sinay-metocean-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinay/openapi/sinay-metocean-api-openapi.yml
- filename: sinay-port-congestion-api-openapi.yml
  format: yaml
  label: Sinay Port Congestion API
  slug: sinay-port-congestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinay/openapi/sinay-port-congestion-api-openapi.yml
- filename: sinay-ports-and-vessels-api-openapi.yml
  format: yaml
  label: Sinay Ports and Vessels API
  slug: sinay-ports-and-vessels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinay/openapi/sinay-ports-and-vessels-api-openapi.yml
- filename: sinay-usage-api-openapi.yml
  format: yaml
  label: Sinay Usage API
  slug: sinay-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sinay/openapi/sinay-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: sinay.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 12 06:35:20 2027 GMT
  host: sinay.ai
  hsts: true
  hsts_max_age: 2592000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 06:35:20 2027 GMT
  host: api.sinay.ai
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Sinay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sinay, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Sinay
provider_slug: sinay
slug: sinay-domain-security
source_filename: sinay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sinay.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:35:20 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\n- host: api.sinay.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 06:35:20 2027 GMT\n  hsts: null\ndomains:\n- domain: sinay.ai\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sinay/security/sinay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Vessel Tracking
- AIS
- Maritime
- Maritime Data
- Weather
- CO2 Emissions
- Port Congestion
- Ship Tracking
- ETA
- Ocean Data
---
