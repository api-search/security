---
api_specs:
- filename: aviation-edge-reference-api-openapi.yml
  format: yaml
  label: Aviation Edge Reference API
  slug: aviation-edge-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviation-edge/openapi/aviation-edge-reference-api-openapi.yml
- filename: aviation-edge-satellites-api-openapi.yml
  format: yaml
  label: Aviation Edge Satellites API
  slug: aviation-edge-satellites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviation-edge/openapi/aviation-edge-satellites-api-openapi.yml
- filename: aviation-edge-schedules-api-openapi.yml
  format: yaml
  label: Aviation Edge Schedules API
  slug: aviation-edge-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviation-edge/openapi/aviation-edge-schedules-api-openapi.yml
- filename: aviation-edge-notams-api-openapi.yml
  format: yaml
  label: Aviation Edge NOTA Ms API
  slug: aviation-edge-notams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviation-edge/openapi/aviation-edge-notams-api-openapi.yml
- filename: aviation-edge-realtime-api-openapi.yml
  format: yaml
  label: Aviation Edge Realtime API
  slug: aviation-edge-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviation-edge/openapi/aviation-edge-realtime-api-openapi.yml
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
  domain: aviation-edge.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  8 23:28:32 2027 GMT
  host: aviation-edge.com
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
name: Aviation Edge Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aviation Edge, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Aviation Edge
provider_slug: aviation-edge
slug: aviation-edge-domain-security
source_filename: aviation-edge-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aviation-edge.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 23:28:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: aviation-edge.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aviation-edge/security/aviation-edge-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Airlines
- Airports
- Aviation
- Flight Data
- Real-Time
---
