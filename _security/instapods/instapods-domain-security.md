---
api_specs:
- filename: instapods-openapi-generated.yml
  format: yaml
  label: ExpressTech Systems API
  slug: instapods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/instapods/openapi/_ae-authored/instapods-openapi-generated.yml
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
  domain: instapods.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 14:19:56 2027 GMT
  host: instapods.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 16 00:52:05 2027 GMT
  host: docs.instapods.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 11:54:58 2027 GMT
  host: app.instapods.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: ExpressTech Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ExpressTech Systems, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ExpressTech Systems
provider_slug: instapods
slug: instapods-domain-security
source_filename: instapods-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: instapods.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 14:19:56 2027 GMT\n  hsts: false\n- host: docs.instapods.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 16 00:52:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.instapods.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 11:54:58 2027 GMT\n  hsts: false\ndomains:\n- domain: instapods.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/instapods/security/instapods-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Deployment
- Cloud
- AI Integration
- Developer Tools
---
