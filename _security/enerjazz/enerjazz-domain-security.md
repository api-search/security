---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: enerjazz.tech
  spf: true
hosts:
- cert_expires: Jan  8 13:33:55 2027 GMT
  host: www.enerjazz.tech
  hsts: true
  hsts_max_age: 31556952
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Enerjazz Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enerjazz, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Enerjazz
provider_slug: enerjazz
slug: enerjazz-domain-security
source_filename: enerjazz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.enerjazz.tech\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  8 13:33:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31556952\ndomains:\n- domain: enerjazz.tech\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/enerjazz/security/enerjazz-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Electric Vehicles
- Battery Swapping
- Lithium-ion Batteries
- Energy Storage
- India
---
