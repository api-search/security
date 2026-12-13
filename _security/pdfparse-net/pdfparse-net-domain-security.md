---
api_specs:
- filename: pdfparse-net-api-openapi.json
  format: json
  label: PdfParse API API
  slug: pdfparse-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfparse-net/openapi/_original/pdfparse-net-api-openapi.json
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pdfparse.net
  spf: true
hosts:
- cert_expires: Feb  8 02:47:53 2027 GMT
  host: pdfparse.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PdfParse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PdfParse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: PdfParse
provider_slug: pdfparse-net
slug: pdfparse-net-domain-security
source_filename: pdfparse-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdfparse.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 02:47:53 2027 GMT\n  hsts: false\ndomains:\n- domain: pdfparse.net\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdfparse-net/security/pdfparse-net-domain-security.yml
summary_line: TLSv1.3
tags:
- Data Extraction
- PDF
- Automation
---
