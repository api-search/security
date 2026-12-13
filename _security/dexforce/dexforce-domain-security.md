---
description: ''
domains:
- caa:
  - dexforce.com.eo.dnse2.com.
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: dexforce.com
  spf: false
hosts:
- cert_expires: Jan 24 23:59:59 2027 GMT
  host: dexforce.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dexforce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dexforce, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Dexforce
provider_slug: dexforce
slug: dexforce-domain-security
source_filename: dexforce-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dexforce.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dexforce.com\n  dnssec: true\n  caa:\n  - dexforce.com.eo.dnse2.com.\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dexforce/security/dexforce-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Robotics
- Artificial Intelligence
- Embodied Intelligence
- Vision Sensors
---
