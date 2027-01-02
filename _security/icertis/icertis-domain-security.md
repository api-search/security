---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: icertis.com
  spf: true
hosts:
- cert_expires: Feb  9 11:18:15 2027 GMT
  host: www.icertis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 21 23:59:59 2027 GMT
  host: developer.icertis.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Icertis Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Icertis, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Icertis
provider_slug: icertis
slug: icertis-domain-security
source_filename: icertis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.icertis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 11:18:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.icertis.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: icertis.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/icertis/security/icertis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Enterprise
- Contract Lifecycle Management
- Contract Intelligence
- Legal Tech
- Artificial Intelligence
- Procurement
- Contract Management
- Software-as-a-Service
---
