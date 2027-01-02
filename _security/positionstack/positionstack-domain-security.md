---
api_specs:
- filename: positionstack-forward-geocoding-api-openapi.yml
  format: yaml
  label: positionstack Forward Geocoding API
  slug: positionstack-forward-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/positionstack/openapi/positionstack-forward-geocoding-api-openapi.yml
- filename: positionstack-reverse-geocoding-api-openapi.yml
  format: yaml
  label: positionstack Reverse Geocoding API
  slug: positionstack-reverse-geocoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/positionstack/openapi/positionstack-reverse-geocoding-api-openapi.yml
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
  domain: positionstack.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Feb  4 17:08:28 2027 GMT
  host: positionstack.com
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
- cert_expires: Feb  4 17:08:28 2027 GMT
  host: api.positionstack.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: positionstack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for positionstack, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: positionstack
provider_slug: positionstack
slug: positionstack-domain-security
source_filename: positionstack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: positionstack.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:08:28 2027 GMT\n  hsts: false\n- host: api.positionstack.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 17:08:28 2027 GMT\n  hsts: null\ndomains:\n- domain: positionstack.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/positionstack/security/positionstack-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Geocoding
- Reverse Geocoding
- Maps
- Location
- Address Validation
- APILayer
- Public APIs
- Geospatial
---
