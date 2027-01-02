---
api_specs:
- filename: lufthansa-cargo-shipment-tracking-api-openapi.yml
  format: yaml
  label: Lufthansa Cargo Shipment Tracking API
  slug: lufthansa-cargo-shipment-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lufthansa-cargo/openapi/lufthansa-cargo-shipment-tracking-api-openapi.yml
- filename: lufthansa-cargo-shipment-tracking-subscribe-api-openapi.yml
  format: yaml
  label: Lufthansa Cargo Shipment Tracking Subscribe API
  slug: lufthansa-cargo-shipment-tracking-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lufthansa-cargo/openapi/lufthansa-cargo-shipment-tracking-subscribe-api-openapi.yml
- filename: lufthansa-cargo-routes-api-openapi.yml
  format: yaml
  label: Lufthansa Cargo Routes API
  slug: lufthansa-cargo-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lufthansa-cargo/openapi/lufthansa-cargo-routes-api-openapi.yml
- filename: lufthansa-cargo-stations-api-openapi.yml
  format: yaml
  label: Lufthansa Cargo Stations API
  slug: lufthansa-cargo-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lufthansa-cargo/openapi/lufthansa-cargo-stations-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: lufthansa-cargo.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 15 23:59:59 2027 GMT
  host: www.lufthansa-cargo.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 17:49:11 2027 GMT
  host: developer.lufthansa-cargo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 24 17:49:11 2027 GMT
  host: api.lufthansa-cargo.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Lufthansa Cargo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lufthansa Cargo, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lufthansa Cargo
provider_slug: lufthansa-cargo
slug: lufthansa-cargo-domain-security
source_filename: lufthansa-cargo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lufthansa-cargo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: developer.lufthansa-cargo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:49:11 2027 GMT\n  hsts: null\n- host: api.lufthansa-cargo.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 17:49:11 2027 GMT\n  hsts: null\ndomains:\n- domain: lufthansa-cargo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/lufthansa-cargo/security/lufthansa-cargo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Logistics
- Supply Chain
- Germany
- Air Cargo
- Freight
- Track and Trace
- Standards
- Aviation
---
