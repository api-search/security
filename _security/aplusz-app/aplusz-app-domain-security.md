---
api_specs:
- filename: aplusz-app-cities-api-openapi.yml
  format: yaml
  label: aplusz-app Cities API
  slug: aplusz-app-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aplusz-app/openapi/aplusz-app-cities-api-openapi.yml
- filename: aplusz-app-fare-api-openapi.yml
  format: yaml
  label: aplusz-app Fare API
  slug: aplusz-app-fare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aplusz-app/openapi/aplusz-app-fare-api-openapi.yml
- filename: aplusz-app-health-api-openapi.yml
  format: yaml
  label: aplusz-app Health API
  slug: aplusz-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aplusz-app/openapi/aplusz-app-health-api-openapi.yml
- filename: aplusz-app-routes-api-openapi.yml
  format: yaml
  label: aplusz-app Routes API
  slug: aplusz-app-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aplusz-app/openapi/aplusz-app-routes-api-openapi.yml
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
  domain: aplusz.app
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 03:56:58 2027 GMT
  host: aplusz.app
  hsts: true
  hsts_max_age: 31536000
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
name: aplusz-app Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for aplusz-app, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: aplusz-app
provider_slug: aplusz-app
slug: aplusz-app-domain-security
source_filename: aplusz-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aplusz.app\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 03:56:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aplusz.app\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aplusz-app/security/aplusz-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Travel
- Airfare
- Search
- Free
- Booking
---
