---
api_specs:
- filename: rock8-cloud-openapi-generated.yml
  format: yaml
  label: Rock8Cloud API
  slug: rock8-cloud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rock8-cloud/openapi/_ae-authored/rock8-cloud-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rock8.cloud
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 10:41:13 2027 GMT
  host: rock8.cloud
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 25 11:38:33 2027 GMT
  host: docs.rock8.cloud
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 20:57:42 2027 GMT
  host: app.rock8.cloud
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Rock8Cloud Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rock8Cloud, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rock8Cloud
provider_slug: rock8-cloud
slug: rock8-cloud-domain-security
source_filename: rock8-cloud-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rock8.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 10:41:13 2027 GMT\n  hsts: false\n- host: docs.rock8.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 11:38:33 2027 GMT\n  hsts: false\n- host: app.rock8.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 20:57:42 2027 GMT\n  hsts: false\ndomains:\n- domain: rock8.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rock8-cloud/security/rock8-cloud-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- AI-native
- Cloud Platform
- Deployment
- Code Review
---
