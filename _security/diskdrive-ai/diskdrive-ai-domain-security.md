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
  domain: diskdrive.ai
  mta_sts: false
  mx: 1
  null_mx: true
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: May 30 18:07:33 2027 GMT
  host: diskdrive.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: app.diskdrive.ai
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DiskDrive Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DiskDrive, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: DiskDrive
provider_slug: diskdrive-ai
slug: diskdrive-ai-domain-security
source_filename: diskdrive-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: diskdrive.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 30 18:07:33 2027 GMT\n  hsts: false\n- host: app.diskdrive.ai\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: diskdrive.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: true\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/diskdrive-ai/security/diskdrive-ai-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Storage
- Privacy
- Subscription
- Data Ownership
---
