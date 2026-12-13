---
api_specs:
- filename: to-go-dev-openapi-generated.yml
  format: yaml
  label: ToGO API
  slug: to-go-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/to-go-dev/openapi/_ae-authored/to-go-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: to-go.dev
  spf: true
hosts:
- cert_expires: Jan 18 10:50:35 2027 GMT
  host: to-go.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ToGO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ToGO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: ToGO
provider_slug: to-go-dev
slug: to-go-dev-domain-security
source_filename: to-go-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: to-go.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 10:50:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: to-go.dev\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/to-go-dev/security/to-go-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Go
- Framework
- Open Source
- Web Development
---
