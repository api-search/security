---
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
  domain: openio.io
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- host: www.openio.io
  https: false
  https_record:
    present: false
- host: docs.openio.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: OpenIO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OpenIO, probed live across 2 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: OpenIO
provider_slug: openio
slug: openio-domain-security
source_filename: openio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openio.io\n  https_record:\n    present: false\n  https: false\n- host: docs.openio.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: openio.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/openio/security/openio-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
- Infrastructure Saas
- Object Storage
- S3
- Cloud Storage
- Open Source
- OpenStack Swift
- Storage
---
