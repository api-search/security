---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: mariaempanada.com
  spf: true
hosts:
- cert_expires: Feb  3 02:25:37 2027 GMT
  host: www.mariaempanada.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Maria Empanada Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Maria Empanada, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Maria Empanada
provider_slug: maria-empanada
slug: maria-empanada-domain-security
source_filename: maria-empanada-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mariaempanada.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 02:25:37 2027 GMT\n  hsts: false\ndomains:\n- domain: mariaempanada.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maria-empanada/security/maria-empanada-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Restaurant
- Catering
---
