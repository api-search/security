---
api_specs:
- filename: stub-page-pages-api-openapi.yml
  format: yaml
  label: Stub Page Pages API
  slug: stub-page-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stub-page/openapi/stub-page-pages-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-11-25'
    index:
    - alpn:
      - https
      target: stub.page
    published: true
  dnssec: true
  domain: stub.page
  spf: false
hosts:
- cert_expires: Jan 25 12:32:33 2027 GMT
  host: stub.page
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stub Page Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stub Page, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Stub Page
provider_slug: stub-page
slug: stub-page-domain-security
source_filename: stub-page-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stub.page\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 12:32:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stub.page\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: true\n    index:\n    - target: stub.page\n      alpn:\n      - https\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/stub-page/security/stub-page-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Publishing
- Text
- No-Login
- AI-First
---
