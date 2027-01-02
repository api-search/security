---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: immersivewisdom.com
  spf: true
hosts:
- cert_expires: Jan 29 15:28:48 2027 GMT
  host: immersivewisdom.com
  hsts: true
  hsts_max_age: 0
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Immersivewisdom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Immersivewisdom, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Immersivewisdom
provider_slug: immersivewisdom
slug: immersivewisdom-domain-security
source_filename: immersivewisdom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: immersivewisdom.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 15:28:48 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: immersivewisdom.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/immersivewisdom/security/immersivewisdom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Collaboration
- Remote Communications
- Distributed Operations
- Live‑data Briefings
- Government Software
- Defense
---
