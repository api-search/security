---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: d360.com
  spf: true
hosts:
- cert_expires: Jan 26 21:23:12 2027 GMT
  host: d360.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: D360 Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for D360 Bank, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: D360 Bank
provider_slug: d360
slug: d360-domain-security
source_filename: d360-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: d360.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 21:23:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: d360.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/d360/security/d360-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Banking
- Digital Banking
- Islamic Finance
- Saudi Arabia
- Fintech
- Company
---
