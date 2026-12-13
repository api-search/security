---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: fenix24.com
  spf: true
hosts:
- cert_expires: Jan  8 10:48:58 2027 GMT
  host: fenix24.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fenix24 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fenix24, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fenix24
provider_slug: fenix24
slug: fenix24-domain-security
source_filename: fenix24-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fenix24.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 10:48:58 2027 GMT\n  hsts: null\ndomains:\n- domain: fenix24.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fenix24/security/fenix24-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Cybersecurity
- Ransomware Recovery
- Incident Response
- Resilience Platform
- Fortune 500
---
