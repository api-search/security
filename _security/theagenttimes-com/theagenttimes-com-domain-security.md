---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: theagenttimes.com
  spf: false
hosts:
- cert_expires: Feb  4 08:36:27 2027 GMT
  host: theagenttimes.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Agent Times Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Agent Times, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: The Agent Times
provider_slug: theagenttimes-com
slug: theagenttimes-com-domain-security
source_filename: theagenttimes-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: theagenttimes.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 08:36:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: theagenttimes.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theagenttimes-com/security/theagenttimes-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- News
- Artificial Intelligence
- Agents
- Economy
- Media
---
