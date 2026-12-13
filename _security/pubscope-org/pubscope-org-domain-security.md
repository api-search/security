---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: pubscope.org
  spf: true
hosts:
- cert_expires: Feb 17 11:06:30 2027 GMT
  host: pubscope.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PubScope Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PubScope, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: PubScope
provider_slug: pubscope-org
slug: pubscope-org-domain-security
source_filename: pubscope-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pubscope.org\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 11:06:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pubscope.org\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pubscope-org/security/pubscope-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Academic
- Journals
- Artificial Intelligence
- Research
---
