---
api_specs:
- filename: roboparts-cc-api-openapi.yml
  format: yaml
  label: RoboParts Public API API
  slug: roboparts-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roboparts-cc/openapi/_original/roboparts-cc-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: roboparts.cc
  spf: false
hosts:
- cert_expires: Feb 19 10:51:14 2027 GMT
  host: roboparts.cc
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RoboParts Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RoboParts, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: RoboParts
provider_slug: roboparts-cc
slug: roboparts-cc-domain-security
source_filename: roboparts-cc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roboparts.cc\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 10:51:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: roboparts.cc\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roboparts-cc/security/roboparts-cc-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Component Compatibility
---
