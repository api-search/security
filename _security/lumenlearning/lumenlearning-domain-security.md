---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: lumenlearning.com
  spf: true
hosts:
- cert_expires: Jan 15 15:07:10 2027 GMT
  host: www.lumenlearning.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lumen Learning Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lumen Learning, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Lumen Learning
provider_slug: lumenlearning
slug: lumenlearning-domain-security
source_filename: lumenlearning-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lumenlearning.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 15 15:07:10 2027 GMT\n  hsts: false\ndomains:\n- domain: lumenlearning.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lumenlearning/security/lumenlearning-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Education
- EdTech
- Courseware
- Learning
- Higher Education
---
