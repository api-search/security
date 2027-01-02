---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: netpower.com
  spf: true
hosts:
- cert_expires: Mar  6 01:43:29 2027 GMT
  host: netpower.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Netpower Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Netpower, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Netpower
provider_slug: netpower
slug: netpower-domain-security
source_filename: netpower-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: netpower.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 01:43:29 2027 GMT\n  hsts: false\ndomains:\n- domain: netpower.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/netpower/security/netpower-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Energy
- Cleantech
- Power Generation
- Carbon Capture
- Infrastructure
---
