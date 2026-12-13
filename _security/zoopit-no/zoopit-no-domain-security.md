---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zoopit.no
  spf: true
hosts:
- cert_expires: Jan 20 11:00:04 2027 GMT
  host: zoopit.no
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zoopit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zoopit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zoopit
provider_slug: zoopit-no
slug: zoopit-no-domain-security
source_filename: zoopit-no-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zoopit.no\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 11:00:04 2027 GMT\n  hsts: false\ndomains:\n- domain: zoopit.no\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zoopit-no/security/zoopit-no-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Logistics
- Software-as-a-Service
- Route Optimization
- Fleet Management
- API-First
---
