---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: rt4.dev
  spf: true
hosts:
- cert_expires: Feb 11 03:44:06 2027 GMT
  host: rt4.dev
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: RT4 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RT4, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: RT4
provider_slug: rt4-dev
slug: rt4-dev-domain-security
source_filename: rt4-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rt4.dev\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 03:44:06 2027 GMT\n  hsts: false\ndomains:\n- domain: rt4.dev\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rt4-dev/security/rt4-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Digital Transformation
- Artificial Intelligence
- Automation
- Brazil
- Medium Business
---
