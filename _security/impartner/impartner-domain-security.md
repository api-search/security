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
  domain: impartner.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: false
  domain: impartner.live
  spf: false
hosts:
- cert_expires: Jan 26 03:49:10 2027 GMT
  host: www.impartner.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 10 02:18:54 2027 GMT
  host: developer.impartner.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 21 23:59:59 2027 GMT
  host: prod.impartner.live
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Impartner Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Impartner, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Impartner
provider_slug: impartner
slug: impartner-domain-security
source_filename: impartner-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.impartner.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 03:49:10 2027 GMT\n  hsts: false\n- host: developer.impartner.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:18:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: prod.impartner.live\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: impartner.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n- domain: impartner.live\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/impartner/security/impartner-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Software-as-a-Service
- Partner Relationship Management
- PRM
- Channel Management
- Partner Ecosystem
- Through-Channel Marketing
- Sales
- CRM
---
