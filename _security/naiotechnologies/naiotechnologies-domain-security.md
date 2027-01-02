---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: naio-technologies.com
  spf: true
hosts:
- cert_expires: Mar 15 10:09:42 2027 GMT
  host: www.naio-technologies.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Naiotechnologies Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Naiotechnologies, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Naiotechnologies
provider_slug: naiotechnologies
slug: naiotechnologies-domain-security
source_filename: naiotechnologies-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.naio-technologies.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar 15 10:09:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: naio-technologies.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/naiotechnologies/security/naiotechnologies-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Agriculture
- Robotics
- Autonomous
- Sustainability
- French
---
