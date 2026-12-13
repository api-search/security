---
api_specs:
- filename: sigrex-io-openapi-generated.yml
  format: yaml
  label: Sigrex API
  slug: sigrex-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sigrex-io/openapi/_ae-authored/sigrex-io-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: sigrex.io
  spf: true
hosts:
- cert_expires: Jan 31 22:55:26 2027 GMT
  host: sigrex.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sigrex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sigrex, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sigrex
provider_slug: sigrex-io
slug: sigrex-io-domain-security
source_filename: sigrex-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sigrex.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 22:55:26 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sigrex.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sigrex-io/security/sigrex-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Trading
- Automation
- Artificial Intelligence
- JavaScript
- Cryptocurrency
---
