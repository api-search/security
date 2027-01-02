---
api_specs:
- filename: visteon-audio-api-openapi.yml
  format: yaml
  label: Visteon Audio API
  slug: visteon-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visteon/openapi/visteon-audio-api-openapi.yml
- filename: visteon-media-api-openapi.yml
  format: yaml
  label: Visteon Media API
  slug: visteon-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visteon/openapi/visteon-media-api-openapi.yml
- filename: visteon-navigation-api-openapi.yml
  format: yaml
  label: Visteon Navigation API
  slug: visteon-navigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visteon/openapi/visteon-navigation-api-openapi.yml
- filename: visteon-phone-api-openapi.yml
  format: yaml
  label: Visteon Phone API
  slug: visteon-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visteon/openapi/visteon-phone-api-openapi.yml
- filename: visteon-screen-management-api-openapi.yml
  format: yaml
  label: Visteon Screen Management API
  slug: visteon-screen-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visteon/openapi/visteon-screen-management-api-openapi.yml
- filename: visteon-vehicle-api-openapi.yml
  format: yaml
  label: Visteon Vehicle API
  slug: visteon-vehicle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visteon/openapi/visteon-vehicle-api-openapi.yml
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
  domain: visteon.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb  5 15:40:36 2027 GMT
  host: www.visteon.com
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
- host: developer.visteon.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Visteon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Visteon, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Visteon
provider_slug: visteon
slug: visteon-domain-security
source_filename: visteon-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.visteon.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 15:40:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.visteon.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: visteon.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/visteon/security/visteon-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automotive
- Connected Vehicles
- Infotainment
- IoT
- Fortune 500
---
