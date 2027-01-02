---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: nearfieldinstruments.com
  spf: true
hosts:
- cert_expires: Jan 26 12:47:52 2027 GMT
  host: nearfieldinstruments.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nearfield Instruments Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nearfield Instruments, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Nearfield Instruments
provider_slug: nearfield-instruments
slug: nearfield-instruments-domain-security
source_filename: nearfield-instruments-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nearfieldinstruments.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 26 12:47:52 2027 GMT\n  hsts: false\ndomains:\n- domain: nearfieldinstruments.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nearfield-instruments/security/nearfield-instruments-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Metrology
- Microscopy
- Nanotechnology
- Instruments
- Netherlands
---
