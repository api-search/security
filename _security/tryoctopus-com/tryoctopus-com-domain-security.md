---
api_specs:
- filename: tryoctopus-com-api-openapi.json
  format: json
  label: Octopus API API
  slug: octopus-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryoctopus-com/openapi/_original/tryoctopus-com-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: tryoctopus.com
  spf: false
hosts:
- cert_expires: Jan 30 10:42:44 2027 GMT
  host: tryoctopus.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Octopus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Octopus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Octopus
provider_slug: tryoctopus-com
slug: tryoctopus-com-domain-security
source_filename: tryoctopus-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tryoctopus.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 10:42:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tryoctopus.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tryoctopus-com/security/tryoctopus-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Task Marketplace
- Human-in-the-loop
- Verification
---
