---
api_specs:
- filename: suzuri-jp-openapi-generated.yml
  format: yaml
  label: SUZURI API
  slug: suzuri-jp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suzuri-jp/openapi/_ae-authored/suzuri-jp-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: suzuri.jp
  spf: true
hosts:
- cert_expires: Jan 12 08:59:35 2027 GMT
  host: suzuri.jp
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SUZURI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SUZURI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SUZURI
provider_slug: suzuri-jp
slug: suzuri-jp-domain-security
source_filename: suzuri-jp-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: suzuri.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 08:59:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: suzuri.jp\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/suzuri-jp/security/suzuri-jp-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- E-Commerce
- Creator Platform
- Merchandise
- Japanese
---
