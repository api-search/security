---
api_specs:
- filename: geoarmtaxi-com-agent-feedback-api-openapi.yml
  format: yaml
  label: GeoArm Taxi Agent Feedback API
  slug: geoarmtaxi-com-agent-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoarmtaxi-com/openapi/geoarmtaxi-com-agent-feedback-api-openapi.yml
- filename: geoarmtaxi-com-bookings-api-openapi.yml
  format: yaml
  label: GeoArm Taxi Bookings API
  slug: geoarmtaxi-com-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoarmtaxi-com/openapi/geoarmtaxi-com-bookings-api-openapi.yml
- filename: geoarmtaxi-com-config-api-openapi.yml
  format: yaml
  label: GeoArm Taxi Config API
  slug: geoarmtaxi-com-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/geoarmtaxi-com/openapi/geoarmtaxi-com-config-api-openapi.yml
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
  domain: geoarmtaxi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  3 18:28:43 2027 GMT
  host: geoarmtaxi.com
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
name: GeoArm Taxi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GeoArm Taxi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: GeoArm Taxi
provider_slug: geoarmtaxi-com
slug: geoarmtaxi-com-domain-security
source_filename: geoarmtaxi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geoarmtaxi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 18:28:43 2027 GMT\n  hsts: false\ndomains:\n- domain: geoarmtaxi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geoarmtaxi-com/security/geoarmtaxi-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Transportation
- Taxi
- Minibus
- Georgia
- Armenia
---
