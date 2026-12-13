---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: fifteen.net
  spf: false
hosts:
- cert_expires: Jan 14 20:27:12 2027 GMT
  host: www.fifteen.net
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fifteen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fifteen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Fifteen
provider_slug: fifteen
slug: fifteen-domain-security
source_filename: fifteen-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.fifteen.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 20:27:12 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: fifteen.net\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fifteen/security/fifteen-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
---
