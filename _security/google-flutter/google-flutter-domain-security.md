---
api_specs:
- filename: google-flutter-documentation-api-openapi.yml
  format: yaml
  label: Google Flutter Documentation API
  slug: google-flutter-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-flutter/openapi/google-flutter-documentation-api-openapi.yml
- filename: google-flutter-packages-api-openapi.yml
  format: yaml
  label: Google Flutter Packages API
  slug: google-flutter-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-flutter/openapi/google-flutter-packages-api-openapi.yml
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
  domain: flutter.dev
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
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
- cert_expires: Feb  1 20:26:32 2027 GMT
  host: www.flutter.dev
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 08:31:31 2027 GMT
  host: flutter.dev
  hsts: true
  hsts_max_age: 31556926
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  4 17:20:50 2027 GMT
  host: pub.dev
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Google Flutter Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Google Flutter, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Google Flutter
provider_slug: google-flutter
slug: google-flutter-domain-security
source_filename: google-flutter-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.flutter.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 20:26:32 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: flutter.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 08:31:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\n- host: pub.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 17:20:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: flutter.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n\
  - domain: pub.dev\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/google-flutter/security/google-flutter-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Cross-Platform
- Dart
- Google
- Mobile Development
- Open Source
- UI Framework
---
