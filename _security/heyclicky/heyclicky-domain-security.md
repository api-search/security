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
  domain: heyclicky.com
  spf: true
hosts:
- cert_expires: Jan 20 11:53:47 2027 GMT
  host: heyclicky.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 21 13:45:37 2027 GMT
  host: www.heyclicky.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Heyclicky Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Heyclicky, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Heyclicky
provider_slug: heyclicky
slug: heyclicky-domain-security
source_filename: heyclicky-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: heyclicky.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 11:53:47 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.heyclicky.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 13:45:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: heyclicky.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/heyclicky/security/heyclicky-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Assistant
- macOS
- Desktop
- Productivity
- Agents
- Consumer
- Y Combinator
---
