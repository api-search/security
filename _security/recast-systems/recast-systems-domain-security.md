---
api_specs:
- filename: recast-systems-delivery-api-openapi.yml
  format: yaml
  label: Recast Systems Delivery API
  slug: recast-systems-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recast-systems/openapi/recast-systems-delivery-api-openapi.yml
- filename: recast-systems-keys-api-openapi.yml
  format: yaml
  label: Recast Systems Keys API
  slug: recast-systems-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recast-systems/openapi/recast-systems-keys-api-openapi.yml
- filename: recast-systems-public-api-openapi.yml
  format: yaml
  label: Recast Systems Public API
  slug: recast-systems-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recast-systems/openapi/recast-systems-public-api-openapi.yml
- filename: recast-systems-runs-api-openapi.yml
  format: yaml
  label: Recast Systems Runs API
  slug: recast-systems-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recast-systems/openapi/recast-systems-runs-api-openapi.yml
- filename: recast-systems-setups-api-openapi.yml
  format: yaml
  label: Recast Systems Setups API
  slug: recast-systems-setups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recast-systems/openapi/recast-systems-setups-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: recastsystems.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - twilio
hosts:
- cert_expires: Feb 15 20:05:15 2027 GMT
  host: recastsystems.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Recast Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Recast Systems, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Recast Systems
provider_slug: recast-systems
slug: recast-systems-domain-security
source_filename: recast-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recastsystems.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:05:15 2027 GMT\n  hsts: false\ndomains:\n- domain: recastsystems.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - twilio\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recast-systems/security/recast-systems-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Weather
- Weather Modification
- Cloud Seeding
- Numerical Weather Prediction
- GPU
- Forecasting
- Open Source
---
