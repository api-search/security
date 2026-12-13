---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: drinklmnt.com
  spf: true
hosts:
- cert_expires: Feb 19 16:19:34 2027 GMT
  host: drinklmnt.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Drink LMNT, INC. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Drink LMNT, INC., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Drink LMNT, INC.
provider_slug: drinklmnt
slug: drinklmnt-domain-security
source_filename: drinklmnt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: drinklmnt.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 16:19:34 2027 GMT\n  hsts: false\ndomains:\n- domain: drinklmnt.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/drinklmnt/security/drinklmnt-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Electrolytes
- Hydration
- Health
- Paleo
- Keto
- Vegan
---
