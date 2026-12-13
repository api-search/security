---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: sunago-matrix.com
  spf: true
hosts:
- cert_expires: Dec 31 17:15:14 2026 GMT
  host: sunago-matrix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SUNAGO Matrix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SUNAGO Matrix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: SUNAGO Matrix
provider_slug: sunago-matrix-com
slug: sunago-matrix-com-domain-security
source_filename: sunago-matrix-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sunago-matrix.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 31 17:15:14 2026 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sunago-matrix.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sunago-matrix-com/security/sunago-matrix-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Timesheets
- Project Management
- CRM
- Human Resources
- Consulting
- Payroll
---
