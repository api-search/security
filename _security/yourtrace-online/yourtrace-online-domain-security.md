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
  domain: yourtrace.online
  spf: true
hosts:
- cert_expires: Feb 18 19:01:28 2027 GMT
  host: yourtrace.online
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Trace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trace, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Trace
provider_slug: yourtrace-online
slug: yourtrace-online-domain-security
source_filename: yourtrace-online-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: yourtrace.online\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 19:01:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: yourtrace.online\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/yourtrace-online/security/yourtrace-online-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- News
- Artificial Intelligence
- Technology
- Open Source
- Free
---
