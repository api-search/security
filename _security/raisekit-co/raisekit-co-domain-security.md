---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: raisekit.co
  spf: false
hosts:
- cert_expires: Jan 11 13:52:53 2027 GMT
  host: raisekit.co
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RaiseKit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RaiseKit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: RaiseKit
provider_slug: raisekit-co
slug: raisekit-co-domain-security
source_filename: raisekit-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: raisekit.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 13:52:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: raisekit.co\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/raisekit-co/security/raisekit-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fundraising
- CRM
- Web3
- Venture Capital
- Artificial Intelligence
- Mac App
- Directory
---
