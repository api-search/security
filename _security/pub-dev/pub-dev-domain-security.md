---
api_specs:
- filename: pub-dev-openapi-generated.yml
  format: yaml
  label: pub.dev Packages API
  slug: pub-dev-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pub-dev/openapi/_ae-authored/pub-dev-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pub.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 17:20:50 2027 GMT
  host: pub.dev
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
name: pub.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pub.dev, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: pub.dev
provider_slug: pub-dev
slug: pub-dev-domain-security
source_filename: pub-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pub.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 17:20:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pub.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pub-dev/security/pub-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Dart
- Flutter
- Package Registry
- Package Management
- Open Source
---
