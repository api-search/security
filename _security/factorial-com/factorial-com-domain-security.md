---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: factorial.com
  spf: true
hosts:
- cert_expires: Feb  9 13:16:49 2027 GMT
  host: factorial.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Factorial Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Factorial, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Factorial
provider_slug: factorial-com
slug: factorial-com-domain-security
source_filename: factorial-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: factorial.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 13:16:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: factorial.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/factorial-com/security/factorial-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Human Resources
- Payroll
- Talent Management
- Artificial Intelligence
- Business Software
---
