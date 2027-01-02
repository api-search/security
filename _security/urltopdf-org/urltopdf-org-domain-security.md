---
api_specs:
- filename: urltopdf-org-openapi-generated.yml
  format: yaml
  label: URL to PDF API
  slug: urltopdf-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/urltopdf-org/openapi/_ae-authored/urltopdf-org-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: urltopdf.org
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 25 06:37:04 2027 GMT
  host: urltopdf.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: URL to PDF Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for URL to PDF, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: URL to PDF
provider_slug: urltopdf-org
slug: urltopdf-org-domain-security
source_filename: urltopdf-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: urltopdf.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 06:37:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: urltopdf.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/urltopdf-org/security/urltopdf-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- PDF
- Conversion
- Web Tool
- United Kingdom
---
