---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: forgeglobal.com
  spf: true
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: magnetbeauty.com
  spf: true
hosts:
- cert_expires: Feb 11 00:32:30 2027 GMT
  host: forgeglobal.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 26 22:46:50 2027 GMT
  host: magnetbeauty.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Magnet Beauty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Magnet Beauty, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Magnet Beauty
provider_slug: magnet
slug: magnet-domain-security
source_filename: magnet-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: forgeglobal.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 00:32:30 2027 GMT\n  hsts: null\n- host: magnetbeauty.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 22:46:50 2027 GMT\n  hsts: false\ndomains:\n- domain: forgeglobal.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n- domain: magnetbeauty.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/magnet/security/magnet-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
