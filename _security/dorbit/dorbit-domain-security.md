---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: true
  domain: dorbit.com
  spf: true
hosts:
- cert_expires: Feb 11 18:23:18 2027 GMT
  host: dorbit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: D-Orbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for D-Orbit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: D-Orbit
provider_slug: dorbit
slug: dorbit-domain-security
source_filename: dorbit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dorbit.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 18:23:18 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dorbit.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dorbit/security/dorbit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Space
- Satellite
- Logistics
- Deorbit
- In‑orbit services
---
