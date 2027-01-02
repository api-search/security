---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: quantummotion.com
  spf: true
hosts:
- cert_expires: Jan 30 10:39:53 2027 GMT
  host: quantummotion.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quantummotion Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quantummotion, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Quantummotion
provider_slug: quantummotion
slug: quantummotion-domain-security
source_filename: quantummotion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quantummotion.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 10:39:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quantummotion.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quantummotion/security/quantummotion-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Quantum Computing
- Scientific Computing
- Semiconductor Technology
---
