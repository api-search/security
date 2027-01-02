---
api_specs:
- filename: carsxe-specifications-api-openapi.yml
  format: yaml
  label: CarsXE Specifications API
  slug: carsxe-specifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-specifications-api-openapi.yml
- filename: carsxe-market-value-api-openapi.yml
  format: yaml
  label: CarsXE Market Value API
  slug: carsxe-market-value-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-market-value-api-openapi.yml
- filename: carsxe-recalls-api-openapi.yml
  format: yaml
  label: CarsXE Recalls API
  slug: carsxe-recalls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-recalls-api-openapi.yml
- filename: carsxe-history-api-openapi.yml
  format: yaml
  label: CarsXE History API
  slug: carsxe-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-history-api-openapi.yml
- filename: carsxe-images-api-openapi.yml
  format: yaml
  label: CarsXE Images API
  slug: carsxe-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-images-api-openapi.yml
- filename: carsxe-recognition-api-openapi.yml
  format: yaml
  label: CarsXE Recognition API
  slug: carsxe-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-recognition-api-openapi.yml
- filename: carsxe-year-make-model-api-openapi.yml
  format: yaml
  label: CarsXE Year Make Model API
  slug: carsxe-year-make-model-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-year-make-model-api-openapi.yml
- filename: carsxe-lien-theft-api-openapi.yml
  format: yaml
  label: CarsXE Lien & Theft API
  slug: carsxe-lien-theft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-lien-theft-api-openapi.yml
- filename: carsxe-auth-api-openapi.yml
  format: yaml
  label: CarsXE Auth API
  slug: carsxe-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-auth-api-openapi.yml
- filename: carsxe-plate-decoder-api-openapi.yml
  format: yaml
  label: CarsXE Plate Decoder API
  slug: carsxe-plate-decoder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-plate-decoder-api-openapi.yml
- filename: carsxe-collateral-score-api-openapi.yml
  format: yaml
  label: CarsXE Collateral Score API
  slug: carsxe-collateral-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-collateral-score-api-openapi.yml
- filename: carsxe-vehicle-tco-api-openapi.yml
  format: yaml
  label: CarsXE Vehicle TCO API
  slug: carsxe-vehicle-tco-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-vehicle-tco-api-openapi.yml
- filename: carsxe-vin-watchlist-api-openapi.yml
  format: yaml
  label: CarsXE VIN Watchlist API
  slug: carsxe-vin-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carsxe/openapi/carsxe-vin-watchlist-api-openapi.yml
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
  domain: carsxe.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Mar 16 05:56:10 2027 GMT
  host: carsxe.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 20:15:26 2027 GMT
  host: api.carsxe.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 19 23:58:00 2027 GMT
  host: mcp.carsxe.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: CarsXE Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CarsXE, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CarsXE
provider_slug: carsxe
slug: carsxe-domain-security
source_filename: carsxe-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: carsxe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 05:56:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.carsxe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 20:15:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.carsxe.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 23:58:00 2027 GMT\n  hsts: null\ndomains:\n- domain: carsxe.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carsxe/security/carsxe-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automotive
- Vehicles
- VIN
- Vehicle Data
- License Plate
- OCR
- Automobiles
- Recalls
- Market Value
- Vehicle History
- MCP
- Agents
---
