---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: streetjournal.si
  spf: true
hosts:
- cert_expires: Jan  9 11:43:39 2027 GMT
  host: streetjournal.si
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Street Journal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Street Journal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Street Journal
provider_slug: streetjournal-si
slug: streetjournal-si-domain-security
source_filename: streetjournal-si-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: streetjournal.si\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 11:43:39 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: streetjournal.si\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/streetjournal-si/security/streetjournal-si-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Stock News
- Subscription Service
---
