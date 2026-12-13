---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dnssec: false
  domain: pb-runner.com
  spf: true
hosts:
- cert_expires: Feb 15 18:44:23 2027 GMT
  host: pb-runner.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PB-Runner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PB-Runner, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PB-Runner
provider_slug: pb-runner-com
slug: pb-runner-com-domain-security
source_filename: pb-runner-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pb-runner.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 18:44:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: pb-runner.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n"
source_yaml_url: https://artifacts.apis.io/pb-runner-com/security/pb-runner-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Running
- Artificial Intelligence
- Health
- Fitness
- Coaching
---
