---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: invitris.com
  spf: false
hosts:
- cert_expires: Jan 21 11:27:36 2027 GMT
  host: invitris.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Invitris Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Invitris, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Invitris
provider_slug: invitris
slug: invitris-domain-security
source_filename: invitris-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: invitris.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 11:27:36 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: invitris.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/invitris/security/invitris-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Biotechnology
- Artificial Intelligence
- Biomanufacturing
- Personalized Medicine
- Antimicrobial Resistance
---
