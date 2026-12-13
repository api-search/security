---
api_specs:
- filename: pdf-to-md-app-conversions-api-openapi.yml
  format: yaml
  label: PDF to MD Conversions API
  slug: pdf-to-md-app-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-to-md-app/openapi/pdf-to-md-app-conversions-api-openapi.yml
- filename: pdf-to-md-app-uploads-api-openapi.yml
  format: yaml
  label: PDF to MD Uploads API
  slug: pdf-to-md-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-to-md-app/openapi/pdf-to-md-app-uploads-api-openapi.yml
- filename: pdf-to-md-app-usage-api-openapi.yml
  format: yaml
  label: PDF to MD Usage API
  slug: pdf-to-md-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdf-to-md-app/openapi/pdf-to-md-app-usage-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: pdf-to-md.app
  spf: true
hosts:
- cert_expires: Feb  2 07:57:55 2027 GMT
  host: pdf-to-md.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PDF to MD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDF to MD, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PDF to MD
provider_slug: pdf-to-md-app
slug: pdf-to-md-app-domain-security
source_filename: pdf-to-md-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdf-to-md.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 07:57:55 2027 GMT\n  hsts: false\ndomains:\n- domain: pdf-to-md.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pdf-to-md-app/security/pdf-to-md-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- PDF
- Conversion
- Markdown
- OCR
- Automation
---
