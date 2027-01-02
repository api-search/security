---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: galaxea-dynamics.com
  spf: true
hosts:
- cert_expires: Jan 25 07:28:01 2027 GMT
  host: galaxea-dynamics.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Galaxea Dynamics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Galaxea Dynamics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Galaxea Dynamics
provider_slug: galaxea-dynamics
slug: galaxea-dynamics-domain-security
source_filename: galaxea-dynamics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: galaxea-dynamics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 07:28:01 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: galaxea-dynamics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/galaxea-dynamics/security/galaxea-dynamics-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Robotics
- Artificial Intelligence
- Automation
- Hardware
---
