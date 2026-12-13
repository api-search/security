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
  domain: vanauto.pl
  spf: true
hosts:
- cert_expires: Jan  4 14:40:49 2027 GMT
  host: vanauto.pl
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: VanAuto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VanAuto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VanAuto
provider_slug: vanauto-pl
slug: vanauto-pl-domain-security
source_filename: vanauto-pl-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vanauto.pl\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  4 14:40:49 2027 GMT\n  hsts: false\ndomains:\n- domain: vanauto.pl\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vanauto-pl/security/vanauto-pl-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Marketplace
- Camper
- Poland
- E-Commerce
---
