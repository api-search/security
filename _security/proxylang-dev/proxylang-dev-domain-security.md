---
api_specs:
- filename: proxylang-dev-openapi-generated.yml
  format: yaml
  label: Proxylang API
  slug: proxylang-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxylang-dev/openapi/_ae-authored/proxylang-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: proxylang.dev
  spf: true
hosts:
- cert_expires: Jan  8 06:06:32 2027 GMT
  host: proxylang.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Proxylang Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Proxylang, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Proxylang
provider_slug: proxylang-dev
slug: proxylang-dev-domain-security
source_filename: proxylang-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: proxylang.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 06:06:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: proxylang.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/proxylang-dev/security/proxylang-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Translation
- Artificial Intelligence
- Localization
- Software-as-a-Service
- Multilingual
---
