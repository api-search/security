---
api_specs:
- filename: useclippy-cc-items-api-openapi.yml
  format: yaml
  label: Clippy Items API
  slug: useclippy-cc-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useclippy-cc/openapi/useclippy-cc-items-api-openapi.yml
- filename: useclippy-cc-media-api-openapi.yml
  format: yaml
  label: Clippy Media API
  slug: useclippy-cc-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useclippy-cc/openapi/useclippy-cc-media-api-openapi.yml
- filename: useclippy-cc-rooms-api-openapi.yml
  format: yaml
  label: Clippy Rooms API
  slug: useclippy-cc-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/useclippy-cc/openapi/useclippy-cc-rooms-api-openapi.yml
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
  domain: useclippy.cc
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 25 17:02:52 2027 GMT
  host: useclippy.cc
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Clippy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clippy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Clippy
provider_slug: useclippy-cc
slug: useclippy-cc-domain-security
source_filename: useclippy-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: useclippy.cc\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:02:52 2027 GMT\n  hsts: null\ndomains:\n- domain: useclippy.cc\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/useclippy-cc/security/useclippy-cc-domain-security.yml
summary_line: TLSv1.3
tags:
- Clipboard
- Collaboration
- Real-Time
- File Sharing
- Productivity
---
