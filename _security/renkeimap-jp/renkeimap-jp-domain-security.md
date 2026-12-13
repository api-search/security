---
api_specs:
- filename: renkeimap-jp-openapi-generated.yml
  format: yaml
  label: IT連携マップ API
  slug: renkeimap-jp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/renkeimap-jp/openapi/_ae-authored/renkeimap-jp-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: renkeimap.jp
  spf: true
hosts:
- cert_expires: Jan  9 12:53:07 2027 GMT
  host: renkeimap.jp
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IT連携マップ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IT連携マップ, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: IT連携マップ
provider_slug: renkeimap-jp
slug: renkeimap-jp-domain-security
source_filename: renkeimap-jp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: renkeimap.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 12:53:07 2027 GMT\n  hsts: false\ndomains:\n- domain: renkeimap.jp\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/renkeimap-jp/security/renkeimap-jp-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Integration
- Software-as-a-Service
- Japanese
---
