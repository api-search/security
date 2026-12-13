---
api_specs:
- filename: professorotter-com-catalog-api-openapi.yml
  format: yaml
  label: Professor Otter Catalog API
  slug: professorotter-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/professorotter-com/openapi/professorotter-com-catalog-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: professorotter.com
  spf: true
hosts:
- cert_expires: Jan  2 17:12:56 2027 GMT
  host: professorotter.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Professor Otter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Professor Otter, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Professor Otter
provider_slug: professorotter-com
slug: professorotter-com-domain-security
source_filename: professorotter-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: professorotter.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  2 17:12:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: professorotter.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/professorotter-com/security/professorotter-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Education
- Kids
- Printable
- Puzzles
- Free
---
