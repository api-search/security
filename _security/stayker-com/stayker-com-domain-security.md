---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: true
  domain: stayker.com
  spf: true
hosts:
- cert_expires: Jan 30 15:56:08 2027 GMT
  host: stayker.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Stayker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stayker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Stayker
provider_slug: stayker-com
slug: stayker-com-domain-security
source_filename: stayker-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: stayker.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 15:56:08 2027 GMT\n  hsts: false\ndomains:\n- domain: stayker.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stayker-com/security/stayker-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Hotel Booking
- AI Agents
- Travel Platform
- Event Booking
- Hotel Distribution
---
