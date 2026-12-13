---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sondaze.pro
  spf: true
hosts:
- cert_expires: Feb 11 15:52:48 2027 GMT
  host: sondaze.pro
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sondaze.pro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sondaze.pro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Sondaze.pro
provider_slug: sondaze-pro
slug: sondaze-pro-domain-security
source_filename: sondaze-pro-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sondaze.pro\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 15:52:48 2027 GMT\n  hsts: false\ndomains:\n- domain: sondaze.pro\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sondaze-pro/security/sondaze-pro-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Polling
- Elections
- Data
- Poland
---
