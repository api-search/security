---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: steep.app
  spf: true
hosts:
- cert_expires: Feb  5 21:46:29 2027 GMT
  host: steep.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Steep Analytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Steep Analytics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Steep Analytics
provider_slug: steep-app
slug: steep-app-domain-security
source_filename: steep-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: steep.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 21:46:29 2027 GMT\n  hsts: false\ndomains:\n- domain: steep.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/steep-app/security/steep-app-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- AI Analytics
- Data Platform
- Software-as-a-Service
- Stockholm
- Enterprise
---
