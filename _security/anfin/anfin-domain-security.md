---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: anfin.vn
  spf: true
hosts:
- cert_expires: Feb  6 04:18:56 2027 GMT
  host: anfin.vn
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Anfin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Anfin, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Anfin
provider_slug: anfin
slug: anfin-domain-security
source_filename: anfin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: anfin.vn\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 04:18:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: anfin.vn\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/anfin/security/anfin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Fintech
- Investing
- Stock Trading
- Consumer Finance
- Vietnam
- Y Combinator
---
