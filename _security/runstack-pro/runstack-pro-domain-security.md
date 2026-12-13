---
api_specs:
- filename: runstack-pro-openapi-generated.yml
  format: yaml
  label: RunStack API
  slug: runstack-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runstack-pro/openapi/_ae-authored/runstack-pro-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: runstack.pro
  spf: false
hosts:
- cert_expires: Feb 20 14:37:36 2027 GMT
  host: runstack.pro
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RunStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RunStack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: RunStack
provider_slug: runstack-pro
slug: runstack-pro-domain-security
source_filename: runstack-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runstack.pro\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:37:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: runstack.pro\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runstack-pro/security/runstack-pro-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- DevOps
- Infrastructure
- Utilities
- Automation
- Guides
---
