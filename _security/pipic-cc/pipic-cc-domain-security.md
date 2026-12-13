---
api_specs:
- filename: pipic-cc-compress-api-openapi.yml
  format: yaml
  label: PiPic Compress API
  slug: pipic-cc-compress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipic-cc/openapi/pipic-cc-compress-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    agents: []
    checked: '2026-11-21'
    index:
    - alpn:
      - h2
      - h3
      target: pipic.cc
    published: true
  dnssec: true
  domain: pipic.cc
  spf: true
hosts:
- cert_expires: Feb  9 01:11:38 2027 GMT
  host: pipic.cc
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PiPic Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PiPic, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: PiPic
provider_slug: pipic-cc
slug: pipic-cc-domain-security
source_filename: pipic-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pipic.cc\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 01:11:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pipic.cc\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: true\n    index:\n    - target: pipic.cc\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/pipic-cc/security/pipic-cc-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Image Compression
- Open Source
- CLI Tool
- Privacy
---
