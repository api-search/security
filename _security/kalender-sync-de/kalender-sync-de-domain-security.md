---
api_specs:
- filename: kalender-sync-de-v1-openapi.json
  format: json
  label: Kalender Sync API V1 API
  slug: kalender-sync-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kalender-sync-de/openapi/_original/kalender-sync-de-v1-openapi.json
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kalender-sync.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  9 19:22:05 2027 GMT
  host: kalender-sync.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 19:22:05 2027 GMT
  host: docs.kalender-sync.de
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 16:10:23 2027 GMT
  host: api.kalender-sync.de
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kalender Sync Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kalender Sync, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kalender Sync
provider_slug: kalender-sync-de
slug: kalender-sync-de-domain-security
source_filename: kalender-sync-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kalender-sync.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 19:22:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.kalender-sync.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 19:22:05 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.kalender-sync.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 16:10:23 2027 GMT\n  hsts: null\ndomains:\n- domain: kalender-sync.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n\
  \    published: false\n"
source_yaml_url: https://artifacts.apis.io/kalender-sync-de/security/kalender-sync-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
