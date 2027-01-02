---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: zest.jp
  spf: true
hosts:
- cert_expires: Feb 12 05:49:32 2027 GMT
  host: zest.jp
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ZEST Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ZEST, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ZEST
provider_slug: zest4
slug: zest4-domain-security
source_filename: zest4-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zest.jp\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 05:49:32 2027 GMT\n  hsts: false\ndomains:\n- domain: zest.jp\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zest4/security/zest4-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Healthcare
- Home Care
- Home Visit Nursing
- Scheduling
- Route Optimization
- Software-as-a-Service
- Japan
---
