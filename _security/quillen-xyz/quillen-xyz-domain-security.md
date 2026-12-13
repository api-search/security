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
  domain: quillen.xyz
  spf: false
hosts:
- cert_expires: Jan 19 07:24:15 2027 GMT
  host: quillen.xyz
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Quillen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quillen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Quillen
provider_slug: quillen-xyz
slug: quillen-xyz-domain-security
source_filename: quillen-xyz-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quillen.xyz\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 07:24:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: quillen.xyz\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quillen-xyz/security/quillen-xyz-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Social Growth
- Outbound Outreach
- Voice AI
- LinkedIn
- X
- Audience Discovery
---
