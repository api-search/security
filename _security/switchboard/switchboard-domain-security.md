---
api_specs:
- filename: switchboard-drivers-api-openapi.yml
  format: yaml
  label: Switchboard Drivers API
  slug: switchboard-drivers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-drivers-api-openapi.yml
- filename: switchboard-eld-events-api-openapi.yml
  format: yaml
  label: Switchboard ELD Events API
  slug: switchboard-eld-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-eld-events-api-openapi.yml
- filename: switchboard-hos-summary-api-openapi.yml
  format: yaml
  label: Switchboard HOS Summary API
  slug: switchboard-hos-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-hos-summary-api-openapi.yml
- filename: switchboard-locations-api-openapi.yml
  format: yaml
  label: Switchboard Locations API
  slug: switchboard-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-locations-api-openapi.yml
- filename: switchboard-trailers-api-openapi.yml
  format: yaml
  label: Switchboard Trailers API
  slug: switchboard-trailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-trailers-api-openapi.yml
- filename: switchboard-trip-inspection-api-openapi.yml
  format: yaml
  label: Switchboard Trip Inspection API
  slug: switchboard-trip-inspection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-trip-inspection-api-openapi.yml
- filename: switchboard-vehicles-api-openapi.yml
  format: yaml
  label: Switchboard Vehicles API
  slug: switchboard-vehicles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-vehicles-api-openapi.yml
- filename: switchboard-vision-api-openapi.yml
  format: yaml
  label: Switchboard Vision API
  slug: switchboard-vision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/switchboard/openapi/switchboard-vision-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: onswitchboard.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - facebook
  - google
  - openai
  - stripe
hosts:
- cert_expires: Feb  9 08:00:15 2027 GMT
  host: www.onswitchboard.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Switchboard Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Switchboard, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Switchboard
provider_slug: switchboard
slug: switchboard-domain-security
source_filename: switchboard-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.onswitchboard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 08:00:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: onswitchboard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - facebook\n  - google\n  - openai\n  - stripe\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/switchboard/security/switchboard-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fleet Management
- Telematics
- ELD
- Transportation
- Trucking
- GPS Tracking
- Logistics
---
