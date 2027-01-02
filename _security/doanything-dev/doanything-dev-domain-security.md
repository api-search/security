---
api_specs:
- filename: doanything-dev-openapi-generated.yml
  format: yaml
  label: DoAnything API
  slug: doanything-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doanything-dev/openapi/_ae-authored/doanything-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: doanything.dev
  spf: true
hosts:
- cert_expires: Mar  6 15:12:05 2027 GMT
  host: doanything.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DoAnything Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DoAnything, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: DoAnything
provider_slug: doanything-dev
slug: doanything-dev-domain-security
source_filename: doanything-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: doanything.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 15:12:05 2027 GMT\n  hsts: false\ndomains:\n- domain: doanything.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/doanything-dev/security/doanything-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- LLM
- Open-Weight
- Artificial Intelligence
- Streaming
---
