---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: nuritas.com
  spf: true
hosts:
- cert_expires: Feb 19 18:51:01 2027 GMT
  host: www.nuritas.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nuritas Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nuritas, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Nuritas
provider_slug: nuritas
slug: nuritas-domain-security
source_filename: nuritas-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nuritas.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 18:51:01 2027 GMT\n  hsts: false\ndomains:\n- domain: nuritas.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nuritas/security/nuritas-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- Peptides
- Health
- Nutrition
---
