---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: true
  domain: pumpdata.fun
  spf: true
hosts:
- cert_expires: Jan 13 21:31:54 2027 GMT
  host: pumpdata.fun
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: pumpdata.fun Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for pumpdata.fun, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: pumpdata.fun
provider_slug: pumpdata-fun
slug: pumpdata-fun-domain-security
source_filename: pumpdata-fun-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pumpdata.fun\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 21:31:54 2027 GMT\n  hsts: false\ndomains:\n- domain: pumpdata.fun\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pumpdata-fun/security/pumpdata-fun-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Blockchain
- Data
- Analytics
- Trading
---
