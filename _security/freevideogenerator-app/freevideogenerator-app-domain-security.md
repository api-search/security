---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: freevideogenerator.app
  spf: true
hosts:
- cert_expires: Jan  3 11:59:29 2027 GMT
  host: freevideogenerator.app
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FreeVideoGenerator Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FreeVideoGenerator, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: FreeVideoGenerator
provider_slug: freevideogenerator-app
slug: freevideogenerator-app-domain-security
source_filename: freevideogenerator-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: freevideogenerator.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 11:59:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: freevideogenerator.app\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/freevideogenerator-app/security/freevideogenerator-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video
- Generation
- Free Credits
- Creator Tools
---
