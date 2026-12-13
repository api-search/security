---
api_specs:
- filename: tweek-so-openapi-generated.yml
  format: yaml
  label: Tweek API
  slug: tweek-so-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tweek-so/openapi/_ae-authored/tweek-so-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: tweek.so
  spf: true
hosts:
- cert_expires: Jan  2 00:34:17 2027 GMT
  host: tweek.so
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Tweek Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tweek, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tweek
provider_slug: tweek-so
slug: tweek-so-domain-security
source_filename: tweek-so-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tweek.so\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 00:34:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: tweek.so\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tweek-so/security/tweek-so-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Calendar
- To-Do
- Task Management
---
