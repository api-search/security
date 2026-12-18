---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: f2.ai
  spf: true
hosts:
- cert_expires: Feb 28 16:51:41 2027 GMT
  host: f2.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: F2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for F2, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: F2
provider_slug: f2
slug: f2-domain-security
source_filename: f2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: f2.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 16:51:41 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: f2.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/f2/security/f2-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Private Credit
- Financial Services
- Underwriting
- Private Markets
- Fintech
---
