---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: sparkscribe.app
  spf: false
hosts:
- cert_expires: Jan 21 22:39:50 2027 GMT
  host: sparkscribe.app
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Sparks Scribe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Sparks Scribe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Sparks Scribe
provider_slug: sparkscribe-app
slug: sparkscribe-app-domain-security
source_filename: sparkscribe-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sparkscribe.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 22:39:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: sparkscribe.app\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sparkscribe-app/security/sparkscribe-app-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- NDIS
- Software
- Support Workers
- Australia
---
