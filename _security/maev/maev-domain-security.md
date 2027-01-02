---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: equityzen.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: maev.ai
  spf: false
hosts:
- cert_expires: Jun 13 23:59:59 2027 GMT
  host: equityzen.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  5 03:26:25 2027 GMT
  host: www.maev.ai
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Maev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maev, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Maev
provider_slug: maev
slug: maev-domain-security
source_filename: maev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: equityzen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 13 23:59:59 2027 GMT\n  hsts: null\n- host: www.maev.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 03:26:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: equityzen.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n- domain: maev.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maev/security/maev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
