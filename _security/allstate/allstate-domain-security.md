---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: allstate.com
  spf: true
hosts:
- cert_expires: Mar 10 23:59:59 2027 GMT
  host: www.allstate.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jun 11 23:59:59 2027 GMT
  host: developer.allstate.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Allstate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Allstate, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Allstate
provider_slug: allstate
slug: allstate-domain-security
source_filename: allstate-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.allstate.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: developer.allstate.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 11 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: allstate.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/allstate/security/allstate-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Auto Insurance
- Home Insurance
- Life Insurance
- Personal Lines
- Property and Casualty
---
