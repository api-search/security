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
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: useclippy.cc
  spf: true
hosts:
- cert_expires: Jan 25 17:02:52 2027 GMT
  host: useclippy.cc
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Clippy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clippy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Clippy
provider_slug: useclippy-cc
slug: useclippy-cc-domain-security
source_filename: useclippy-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: useclippy.cc\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:02:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: useclippy.cc\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/useclippy-cc/security/useclippy-cc-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Clipboard
- Collaboration
- Real-Time
- File Sharing
- Productivity
---
