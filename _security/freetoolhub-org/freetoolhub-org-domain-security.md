---
api_specs:
- filename: freetoolhub-org-openapi-generated.yml
  format: yaml
  label: FreeToolHub API
  slug: freetoolhub-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freetoolhub-org/openapi/_ae-authored/freetoolhub-org-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: freetoolhub.org
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 14:47:19 2027 GMT
  host: freetoolhub.org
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
name: FreeToolHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FreeToolHub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: FreeToolHub
provider_slug: freetoolhub-org
slug: freetoolhub-org-domain-security
source_filename: freetoolhub-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: freetoolhub.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 14:47:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: freetoolhub.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/freetoolhub-org/security/freetoolhub-org-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Browser-Based
- No-Login
- PDF
- Image Editing
---
