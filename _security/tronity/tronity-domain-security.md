---
api_specs:
- filename: tronity-authentication-api-openapi.yml
  format: yaml
  label: TRONITY Authentication API
  slug: tronity-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronity/openapi/tronity-authentication-api-openapi.yml
- filename: tronity-charging-battery-api-openapi.yml
  format: yaml
  label: TRONITY Charging & Battery API
  slug: tronity-charging-battery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronity/openapi/tronity-charging-battery-api-openapi.yml
- filename: tronity-commands-api-openapi.yml
  format: yaml
  label: TRONITY Commands API
  slug: tronity-commands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronity/openapi/tronity-commands-api-openapi.yml
- filename: tronity-vehicle-data-api-openapi.yml
  format: yaml
  label: TRONITY Vehicle Data API
  slug: tronity-vehicle-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronity/openapi/tronity-vehicle-data-api-openapi.yml
- filename: tronity-vehicles-api-openapi.yml
  format: yaml
  label: TRONITY Vehicles API
  slug: tronity-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronity/openapi/tronity-vehicles-api-openapi.yml
- filename: tronity-webhooks-api-openapi.yml
  format: yaml
  label: TRONITY Webhooks API
  slug: tronity-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tronity/openapi/tronity-webhooks-api-openapi.yml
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
  domain: tronity.tech
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 07:45:33 2027 GMT
  host: www.tronity.tech
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  3 14:49:29 2027 GMT
  host: app.tronity.tech
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 12 07:45:33 2027 GMT
  host: api.tronity.tech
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: TRONITY Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TRONITY, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: TRONITY
provider_slug: tronity
slug: tronity-domain-security
source_filename: tronity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tronity.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 07:45:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.tronity.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 14:49:29 2027 GMT\n  hsts: false\n- host: api.tronity.tech\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 07:45:33 2027 GMT\n  hsts: null\ndomains:\n- domain: tronity.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tronity/security/tronity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Connected Vehicles
- Electric Vehicles
- Telematics
- Fleet Management
- Vehicle Data
---
