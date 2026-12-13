---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: syncsignature.com
  spf: true
hosts:
- cert_expires: Feb  5 06:12:31 2027 GMT
  host: syncsignature.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SyncSignature Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SyncSignature, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SyncSignature
provider_slug: syncsignature-com
slug: syncsignature-com-domain-security
source_filename: syncsignature-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: syncsignature.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 06:12:31 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: syncsignature.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/syncsignature-com/security/syncsignature-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Email Signature
- Software-as-a-Service
- Google Workspace
- Microsoft 365
- Team Management
---
