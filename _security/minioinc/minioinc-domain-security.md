---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: min.io
  spf: true
hosts:
- cert_expires: Feb 13 12:20:19 2027 GMT
  host: www.min.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MinIO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MinIO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: MinIO
provider_slug: minioinc
slug: minioinc-domain-security
source_filename: minioinc-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.min.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 12:20:19 2027 GMT\n  hsts: false\ndomains:\n- domain: min.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/minioinc/security/minioinc-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Object Storage
- Enterprise AI
- Data Lakehouse
- Security
- Compliance
- Multi-Tenancy
- GPU Training
- NVIDIA Integration
---
