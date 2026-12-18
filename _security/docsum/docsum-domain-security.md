---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: docsum.ai
  spf: true
hosts:
- cert_expires: Feb 11 11:35:13 2027 GMT
  host: www.docsum.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Docsum Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Docsum, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Docsum
provider_slug: docsum
slug: docsum-domain-security
source_filename: docsum-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.docsum.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:35:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: docsum.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/docsum/security/docsum-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Legal Tech
- Contract Management
- Contract Review
- Artificial Intelligence
- Contract Lifecycle Management
- Y Combinator
---
