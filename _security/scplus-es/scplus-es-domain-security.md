---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scplus.es
  spf: true
hosts:
- cert_expires: Jan 23 09:30:06 2027 GMT
  host: scplus.es
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SmartCredit+ Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SmartCredit+, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: SmartCredit+
provider_slug: scplus-es
slug: scplus-es-domain-security
source_filename: scplus-es-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scplus.es\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 09:30:06 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scplus.es\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scplus-es/security/scplus-es-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Mortgage
- Artificial Intelligence
- Spain
- Consumer Finance
---
