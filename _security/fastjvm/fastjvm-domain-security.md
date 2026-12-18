---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: fastjvm.com
  spf: true
hosts:
- cert_expires: Jan 30 01:42:29 2027 GMT
  host: fastjvm.com
  hsts: true
  hsts_max_age: 31556926
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FastJVM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FastJVM, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FastJVM
provider_slug: fastjvm
slug: fastjvm-domain-security
source_filename: fastjvm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fastjvm.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 01:42:29 2027 GMT\n  hsts: true\n  hsts_max_age: 31556926\ndomains:\n- domain: fastjvm.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fastjvm/security/fastjvm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Java
- JVM
- Compilers
- Performance
- Developer Tools
---
