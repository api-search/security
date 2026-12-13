---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: true
  domain: wemoveat.app
  spf: true
hosts:
- cert_expires: Feb 13 11:01:23 2027 GMT
  host: wemoveat.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Moveat Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moveat, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Moveat
provider_slug: wemoveat-app
slug: wemoveat-app-domain-security
source_filename: wemoveat-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wemoveat.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 11:01:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: wemoveat.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wemoveat-app/security/wemoveat-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Fitness
- Coaching
- Health Tech
- Software-as-a-Service
- Nutrition
---
