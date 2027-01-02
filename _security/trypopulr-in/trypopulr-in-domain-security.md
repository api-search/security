---
api_specs:
- filename: trypopulr-in-openapi-generated.yml
  format: yaml
  label: Populr API
  slug: trypopulr-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trypopulr-in/openapi/_ae-authored/trypopulr-in-openapi-generated.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trypopulr.in
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 15 19:36:35 2027 GMT
  host: trypopulr.in
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 23:47:00 2027 GMT
  host: www.trypopulr.in
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Populr Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Populr, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Populr
provider_slug: trypopulr-in
slug: trypopulr-in-domain-security
source_filename: trypopulr-in-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trypopulr.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 19:36:35 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.trypopulr.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 23:47:00 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: trypopulr.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trypopulr-in/security/trypopulr-in-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Marketing
- SEO
- Content Generation
- Software-as-a-Service
---
