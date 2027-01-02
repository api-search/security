---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: burodeingresos.com
  spf: true
hosts:
- cert_expires: Mar  6 13:40:07 2027 GMT
  host: www.burodeingresos.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Buró de Ingresos Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Buró de Ingresos, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Buró de Ingresos
provider_slug: buro-de-ingresos
slug: buro-de-ingresos-domain-security
source_filename: buro-de-ingresos-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.burodeingresos.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 13:40:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: burodeingresos.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/buro-de-ingresos/security/buro-de-ingresos-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- Credit
- Mexico
- Income Verification
---
