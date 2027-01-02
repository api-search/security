---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: evlease.net
  spf: false
hosts:
- cert_expires: Mar 10 09:22:17 2027 GMT
  host: evlease.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: EVLease.net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EVLease.net, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: EVLease.net
provider_slug: evlease-net
slug: evlease-net-domain-security
source_filename: evlease-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: evlease.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 09:22:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: evlease.net\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evlease-net/security/evlease-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Electric Vehicles
- Leasing
- Finance
---
