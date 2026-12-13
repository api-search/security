---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: false
  domain: stoneproject.app
  spf: true
hosts:
- cert_expires: Dec 27 10:51:32 2026 GMT
  host: stoneproject.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stone Project Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stone Project, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Stone Project
provider_slug: stoneproject-app
slug: stoneproject-app-domain-security
source_filename: stoneproject-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stoneproject.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 27 10:51:32 2026 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: stoneproject.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stoneproject-app/security/stoneproject-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Stone
- CRM
- Automation
- Countertops
- Fabrication
---
