---
api_specs:
- filename: zephex-dev-openapi-generated.yml
  format: yaml
  label: Zephex API
  slug: zephex-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zephex-dev/openapi/_ae-authored/zephex-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zephex.dev
  spf: true
hosts:
- cert_expires: Feb 11 17:05:24 2027 GMT
  host: zephex.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zephex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zephex, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zephex
provider_slug: zephex-dev
slug: zephex-dev-domain-security
source_filename: zephex-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zephex.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 17:05:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: zephex.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zephex-dev/security/zephex-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Developer Tools
- HostedMCP
- CLI
---
