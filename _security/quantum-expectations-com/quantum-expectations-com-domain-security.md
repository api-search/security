---
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: quantum-expectations.com
  spf: false
hosts:
- cert_expires: Jan  1 00:39:15 2027 GMT
  host: quantum-expectations.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quantum Expectations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quantum Expectations, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Quantum Expectations
provider_slug: quantum-expectations-com
slug: quantum-expectations-com-domain-security
source_filename: quantum-expectations-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quantum-expectations.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 00:39:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quantum-expectations.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quantum-expectations-com/security/quantum-expectations-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Quantum Computing
- Error Analysis
- Quantum Hardware
---
