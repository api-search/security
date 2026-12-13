---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: robohub.app
  spf: false
hosts:
- cert_expires: Jan  3 08:24:50 2027 GMT
  host: robohub.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RoboHub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RoboHub, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: RoboHub
provider_slug: robohub-app
slug: robohub-app-domain-security
source_filename: robohub-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: robohub.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 08:24:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: robohub.app\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/robohub-app/security/robohub-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Robotics
- Comparison
- E-Commerce
- Artificial Intelligence
- Automation
---
