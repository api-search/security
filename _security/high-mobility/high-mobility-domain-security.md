---
api_specs:
- filename: high-mobility-authentication-api-openapi.yml
  format: yaml
  label: High Mobility Authentication API
  slug: high-mobility-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/high-mobility/openapi/high-mobility-authentication-api-openapi.yml
- filename: high-mobility-fleet-clearance-api-openapi.yml
  format: yaml
  label: High Mobility Fleet Clearance API
  slug: high-mobility-fleet-clearance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/high-mobility/openapi/high-mobility-fleet-clearance-api-openapi.yml
- filename: high-mobility-vehicle-data-api-openapi.yml
  format: yaml
  label: High Mobility Vehicle Data API
  slug: high-mobility-vehicle-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/high-mobility/openapi/high-mobility-vehicle-data-api-openapi.yml
- filename: high-mobility-vehicle-eligibility-api-openapi.yml
  format: yaml
  label: High Mobility Vehicle Eligibility API
  slug: high-mobility-vehicle-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/high-mobility/openapi/high-mobility-vehicle-eligibility-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: high-mobility.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - globalsign
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jan 25 02:05:16 2027 GMT
  host: high-mobility.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 06:23:34 2027 GMT
  host: api.high-mobility.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 21:52:03 2027 GMT
  host: sandbox.api.high-mobility.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: High Mobility Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for High Mobility, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: High Mobility
provider_slug: high-mobility
slug: high-mobility-domain-security
source_filename: high-mobility-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: high-mobility.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 02:05:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.high-mobility.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 06:23:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sandbox.api.high-mobility.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 21:52:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: high-mobility.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n  - globalsign\n  - google\n  - microsoft\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/high-mobility/security/high-mobility-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Automotive
- Connected Vehicles
- IoT
- Vehicle Data
- Mobility
- Telematics
---
