---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: uxspot.io
  spf: true
hosts:
- cert_expires: Feb 25 14:39:33 2027 GMT
  host: uxspot.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UXSpot Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UXSpot, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: UXSpot
provider_slug: uxspot-io
slug: uxspot-io-domain-security
source_filename: uxspot-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uxspot.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 14:39:33 2027 GMT\n  hsts: false\ndomains:\n- domain: uxspot.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uxspot-io/security/uxspot-io-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- UX
- Design
- Tools
- Education
- Open Source
---
