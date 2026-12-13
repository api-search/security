---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: priomate.com
  spf: true
hosts:
- cert_expires: Feb 12 20:14:04 2027 GMT
  host: priomate.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Priomate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Priomate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Priomate
provider_slug: priomate-com
slug: priomate-com-domain-security
source_filename: priomate-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: priomate.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 20:14:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: priomate.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/priomate-com/security/priomate-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Productivity
- Task Management
- Team Collaboration
- Software-as-a-Service
- German
---
