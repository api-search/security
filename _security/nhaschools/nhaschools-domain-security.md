---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: nhaschools.com
  spf: true
hosts:
- cert_expires: Apr  9 23:59:59 2027 GMT
  host: nhaschools.com
  hsts: true
  hsts_max_age: 2592000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nhaschools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nhaschools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nhaschools
provider_slug: nhaschools
slug: nhaschools-domain-security
source_filename: nhaschools-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nhaschools.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 2592000\ndomains:\n- domain: nhaschools.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nhaschools/security/nhaschools-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Charter Schools
- Tuition‑Free Education
- K-12
- Public Education
- Character Development
- School Partnerships
---
