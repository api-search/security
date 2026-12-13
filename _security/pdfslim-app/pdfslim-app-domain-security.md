---
api_specs:
- filename: pdfslim-app-openapi-generated.yml
  format: yaml
  label: PDF Slim API
  slug: pdfslim-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfslim-app/openapi/_ae-authored/pdfslim-app-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pdfslim.app
  spf: true
hosts:
- cert_expires: Jan  5 11:37:00 2027 GMT
  host: pdfslim.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PDF Slim Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDF Slim, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PDF Slim
provider_slug: pdfslim-app
slug: pdfslim-app-domain-security
source_filename: pdfslim-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdfslim.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 11:37:00 2027 GMT\n  hsts: false\ndomains:\n- domain: pdfslim.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdfslim-app/security/pdfslim-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- PDF
- Compression
- Tool
- Open Source
---
