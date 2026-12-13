---
api_specs:
- filename: pdfmd-dev-api-openapi.json
  format: json
  label: 'pdfmd.dev: PDF to Markdown API API'
  slug: pdfmd-dev-pdf-to-markdown-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfmd-dev/openapi/_original/pdfmd-dev-api-openapi.json
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pdfmd.dev
  spf: true
hosts:
- cert_expires: Feb 18 10:12:47 2027 GMT
  host: pdfmd.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: pdfmd.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pdfmd.dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: pdfmd.dev
provider_slug: pdfmd-dev
slug: pdfmd-dev-domain-security
source_filename: pdfmd-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdfmd.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 10:12:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pdfmd.dev\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdfmd-dev/security/pdfmd-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PDF
- Conversion
- LLM
- OCR
---
