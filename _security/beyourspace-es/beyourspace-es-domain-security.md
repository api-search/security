---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: beyourspace.es
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 11 21:29:11 2027 GMT
  host: beyourspace.es
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- host: convierte-json-schema.beyourspace.es
  https: false
  https_record:
    present: false
- host: convierte-lista-tareas.beyourspace.es
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: beyourspace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for beyourspace, probed live across 3 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: beyourspace
provider_slug: beyourspace-es
slug: beyourspace-es-domain-security
source_filename: beyourspace-es-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: beyourspace.es\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 21:29:11 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: convierte-json-schema.beyourspace.es\n  https_record:\n    present: false\n  https: false\n- host: convierte-lista-tareas.beyourspace.es\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: beyourspace.es\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/beyourspace-es/security/beyourspace-es-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- API Catalog
- Pay-per-use
- Automation
- Discovery
- Spanish
---
