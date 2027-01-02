---
api_specs:
- filename: keeptrack-catalog-api-openapi.yml
  format: yaml
  label: KeepTrack Catalog API
  slug: keeptrack-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keeptrack/openapi/keeptrack-catalog-api-openapi.yml
- filename: keeptrack-orbits-api-openapi.yml
  format: yaml
  label: KeepTrack Orbits API
  slug: keeptrack-orbits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keeptrack/openapi/keeptrack-orbits-api-openapi.yml
- filename: keeptrack-positions-api-openapi.yml
  format: yaml
  label: KeepTrack Positions API
  slug: keeptrack-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keeptrack/openapi/keeptrack-positions-api-openapi.yml
- filename: keeptrack-satellites-api-openapi.yml
  format: yaml
  label: KeepTrack Satellites API
  slug: keeptrack-satellites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keeptrack/openapi/keeptrack-satellites-api-openapi.yml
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
  domain: keeptrack.space
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 15 05:49:05 2027 GMT
  host: keeptrack.space
  hsts: false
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
- cert_expires: Feb 15 04:31:58 2027 GMT
  host: www.keeptrack.space
  hsts: false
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
- cert_expires: Feb  1 06:14:06 2027 GMT
  host: api.keeptrack.space
  hsts: false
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: KeepTrack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KeepTrack, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: KeepTrack
provider_slug: keeptrack
slug: keeptrack-domain-security
source_filename: keeptrack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: keeptrack.space\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 05:49:05 2027 GMT\n  hsts: false\n- host: www.keeptrack.space\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 04:31:58 2027 GMT\n  hsts: false\n- host: api.keeptrack.space\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 06:14:06 2027 GMT\n  hsts: false\ndomains:\n- domain: keeptrack.space\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx:\
  \ 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/keeptrack/security/keeptrack-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Satellite
- Space
---
