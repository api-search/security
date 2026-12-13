---
api_specs:
- filename: pdfgate-com-openapi-generated.yml
  format: yaml
  label: PDFGate API
  slug: pdfgate-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfgate-com/openapi/_ae-authored/pdfgate-com-openapi-generated.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pdfgate.com
  spf: true
hosts:
- cert_expires: Jan 28 05:09:34 2027 GMT
  host: pdfgate.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PDFGate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDFGate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PDFGate
provider_slug: pdfgate-com
slug: pdfgate-com-domain-security
source_filename: pdfgate-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdfgate.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 05:09:34 2027 GMT\n  hsts: false\ndomains:\n- domain: pdfgate.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdfgate-com/security/pdfgate-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- PDF
- Documents
- Signature
- Conversion
---
