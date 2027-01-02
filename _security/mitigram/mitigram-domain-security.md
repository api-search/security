---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: mitigram.com
  spf: true
hosts:
- cert_expires: Apr 22 23:59:59 2027 GMT
  host: www.mitigram.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Mitigram Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mitigram, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Mitigram
provider_slug: mitigram
slug: mitigram-domain-security
source_filename: mitigram-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mitigram.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 22 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mitigram.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mitigram/security/mitigram-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Trade Finance
- Corporate Treasury
- Financial Services
- Multi‑Bank Platform
- Trade Workflow
---
