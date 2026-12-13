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
  domain: zitierfest.de
  spf: true
hosts:
- cert_expires: Feb 24 19:57:34 2027 GMT
  host: zitierfest.de
  hsts: true
  hsts_max_age: 15768000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zitierfest Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zitierfest, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Zitierfest
provider_slug: zitierfest-de
slug: zitierfest-de-domain-security
source_filename: zitierfest-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zitierfest.de\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 19:57:34 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\ndomains:\n- domain: zitierfest.de\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zitierfest-de/security/zitierfest-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Legal Tech
- Artificial Intelligence
- German Law
- OpenAI
---
