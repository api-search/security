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
  domain: momofuku.com
  spf: true
hosts:
- cert_expires: Feb 18 05:25:54 2027 GMT
  host: www.momofuku.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Momofuku Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Momofuku, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Momofuku
provider_slug: momofukurestaurantgroup
slug: momofukurestaurantgroup-domain-security
source_filename: momofukurestaurantgroup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.momofuku.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 05:25:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: momofuku.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/momofukurestaurantgroup/security/momofukurestaurantgroup-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Restaurant
- Gift Cards
- Private Events
---
