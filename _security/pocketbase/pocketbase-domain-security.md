---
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
  domain: pocketbase.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 10 09:22:26 2027 GMT
  host: pocketbase.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: your-instance.pocketbase.io
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: PocketBase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PocketBase, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PocketBase
provider_slug: pocketbase
slug: pocketbase-domain-security
source_filename: pocketbase-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pocketbase.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 09:22:26 2027 GMT\n  hsts: false\n- host: your-instance.pocketbase.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: pocketbase.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pocketbase/security/pocketbase-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Backend-as-a-Service
- Open Source
- SQLite
- Real-Time
- Authentication
- File Storage
- REST API
- Self-Hosted
- Go
---
