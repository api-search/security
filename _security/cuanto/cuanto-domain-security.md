---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: cuanto.app
  spf: true
hosts:
- cert_expires: Feb 15 00:45:37 2027 GMT
  host: www.cuanto.app
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cuanto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cuanto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Cuanto
provider_slug: cuanto
slug: cuanto-domain-security
source_filename: cuanto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.cuanto.app\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 00:45:37 2027 GMT\n  hsts: false\ndomains:\n- domain: cuanto.app\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cuanto/security/cuanto-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- E-Commerce
- Marketplace
- Online Store
- Latin America
- Payments
- Small Business
- Y Combinator
---
