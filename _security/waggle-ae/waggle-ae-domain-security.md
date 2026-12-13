---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: waggle.ae
  spf: true
hosts:
- cert_expires: Feb 23 16:42:49 2027 GMT
  host: waggle.ae
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Waggle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Waggle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Waggle
provider_slug: waggle-ae
slug: waggle-ae-domain-security
source_filename: waggle-ae-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: waggle.ae\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 16:42:49 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: waggle.ae\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/waggle-ae/security/waggle-ae-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Automation
- Software
- Dubai
- Enterprise
---
