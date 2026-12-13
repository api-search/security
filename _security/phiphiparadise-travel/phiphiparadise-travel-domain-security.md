---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: phiphiparadise.travel
  spf: true
hosts:
- cert_expires: Feb  1 01:26:25 2027 GMT
  host: phiphiparadise.travel
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Phi Phi Paradise Travel Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phi Phi Paradise Travel, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Phi Phi Paradise Travel
provider_slug: phiphiparadise-travel
slug: phiphiparadise-travel-domain-security
source_filename: phiphiparadise-travel-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phiphiparadise.travel\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 01:26:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: phiphiparadise.travel\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phiphiparadise-travel/security/phiphiparadise-travel-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Tourism
- Thailand
- Koh Phi Phi
- Tours
---
