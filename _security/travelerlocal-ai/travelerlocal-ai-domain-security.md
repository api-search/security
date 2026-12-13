---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: travelerlocal.ai
  spf: true
hosts:
- cert_expires: Jan 14 13:10:44 2027 GMT
  host: travelerlocal.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: TravelerLocal.ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TravelerLocal.ai, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TravelerLocal.ai
provider_slug: travelerlocal-ai
slug: travelerlocal-ai-domain-security
source_filename: travelerlocal-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: travelerlocal.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 14 13:10:44 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: travelerlocal.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/travelerlocal-ai/security/travelerlocal-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Travel
- China
- Reservations
- Guides
---
