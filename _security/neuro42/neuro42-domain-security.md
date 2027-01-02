---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: neuro42.ai
  spf: true
hosts:
- cert_expires: Feb 10 19:48:51 2027 GMT
  host: neuro42.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Neuro42 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Neuro42, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Neuro42
provider_slug: neuro42
slug: neuro42-domain-security
source_filename: neuro42-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: neuro42.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 19:48:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: neuro42.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/neuro42/security/neuro42-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Medical Imaging
- Artificial Intelligence
- Robotics
- Portable MRI
---
