---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: false
  domain: peptlas.com
  spf: true
hosts:
- cert_expires: Feb  1 14:40:30 2027 GMT
  host: peptlas.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Peptlas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Peptlas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Peptlas
provider_slug: peptlas-com
slug: peptlas-com-domain-security
source_filename: peptlas-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: peptlas.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 14:40:30 2027 GMT\n  hsts: false\ndomains:\n- domain: peptlas.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/peptlas-com/security/peptlas-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Peptide
- Legal
- Tracker
- Regulatory
---
