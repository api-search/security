---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: argument.xyz
  spf: true
hosts:
- cert_expires: Feb 21 03:13:58 2027 GMT
  host: argument.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Argument Computer Corporation Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Argument Computer Corporation, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Argument Computer Corporation
provider_slug: argument-computer-corporation
slug: argument-computer-corporation-domain-security
source_filename: argument-computer-corporation-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: argument.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 03:13:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: argument.xyz\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/argument-computer-corporation/security/argument-computer-corporation-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Zero-Knowledge Proofs
- Lean
- Certified Computing
- Open Source
---
