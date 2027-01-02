---
api_specs:
- filename: pdfsmartkit-org-openapi-generated.yml
  format: yaml
  label: PDF Smart Kit API
  slug: pdfsmartkit-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfsmartkit-org/openapi/_ae-authored/pdfsmartkit-org-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-12-23'
    index:
    - alpn:
      - h2
      - h3
      target: pdfsmartkit.org
    published: true
  dnssec: true
  dnssec_validated: true
  domain: pdfsmartkit.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 29 10:43:23 2027 GMT
  host: pdfsmartkit.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PDF Smart Kit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PDF Smart Kit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: PDF Smart Kit
provider_slug: pdfsmartkit-org
slug: pdfsmartkit-org-domain-security
source_filename: pdfsmartkit-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pdfsmartkit.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 10:43:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pdfsmartkit.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-23'\n    published: true\n    index:\n    - target: pdfsmartkit.org\n      alpn:\n      - h2\n      - h3\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/pdfsmartkit-org/security/pdfsmartkit-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- PDF
- Toolkit
- Browser
- Free
---
