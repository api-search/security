---
api_specs:
- filename: runzumi-com-openapi-generated.yml
  format: yaml
  label: Runzumi API
  slug: runzumi-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzumi-com/openapi/_ae-authored/runzumi-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: runzumi.com
  spf: true
hosts:
- cert_expires: Jan  3 19:22:19 2027 GMT
  host: runzumi.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Runzumi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Runzumi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Runzumi
provider_slug: runzumi-com
slug: runzumi-com-domain-security
source_filename: runzumi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runzumi.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 19:22:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: runzumi.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runzumi-com/security/runzumi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CI
- GitHub Actions
- Cloud Computing
- DevOps
- Cost Optimization
---
