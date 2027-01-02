---
api_specs:
- filename: codecrafters-openapi-generated.yml
  format: yaml
  label: CodeCrafters API
  slug: codecrafters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codecrafters/openapi/_ae-authored/codecrafters-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: codecrafters.io
  spf: true
hosts:
- cert_expires: Feb 17 16:26:11 2027 GMT
  host: codecrafters.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CodeCrafters Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CodeCrafters, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CodeCrafters
provider_slug: codecrafters
slug: codecrafters-domain-security
source_filename: codecrafters-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: codecrafters.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 16:26:11 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: codecrafters.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codecrafters/security/codecrafters-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Programming Challenges
- Systems Programming
- Open Source Learning
- Distributed Systems
---
