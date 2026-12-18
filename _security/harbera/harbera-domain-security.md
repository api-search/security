---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: harbera.com
  spf: true
hosts:
- cert_expires: Mar  3 13:20:24 2027 GMT
  host: harbera.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Harbera Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Harbera, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Harbera
provider_slug: harbera
slug: harbera-domain-security
source_filename: harbera-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: harbera.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 13:20:24 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: harbera.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/harbera/security/harbera-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Revenue Cycle Management
- Credentialing
- Payer Enrollment
- Fee Schedules
- Artificial Intelligence
- Automation
---
