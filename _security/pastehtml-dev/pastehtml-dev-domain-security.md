---
api_specs:
- filename: pastehtml-dev-openapi-generated.yml
  format: yaml
  label: PasteHTML API
  slug: pastehtml-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pastehtml-dev/openapi/_ae-authored/pastehtml-dev-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: false
  dnssec: false
  domain: pastehtml.dev
  spf: true
hosts:
- cert_expires: Jan  4 04:20:36 2027 GMT
  host: pastehtml.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PasteHTML Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PasteHTML, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PasteHTML
provider_slug: pastehtml-dev
slug: pastehtml-dev-domain-security
source_filename: pastehtml-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pastehtml.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 04:20:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pastehtml.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n"
source_yaml_url: https://artifacts.apis.io/pastehtml-dev/security/pastehtml-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- HTML
- Sharing
- Web
- Developer Tools
---
