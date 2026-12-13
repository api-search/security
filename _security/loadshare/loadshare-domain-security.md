---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: loadshare.com
  spf: true
hosts:
- cert_expires: Jan 30 03:04:18 2027 GMT
  host: loadshare.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Loadshare Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Loadshare, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Loadshare
provider_slug: loadshare
slug: loadshare-domain-security
source_filename: loadshare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: loadshare.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 03:04:18 2027 GMT\n  hsts: false\ndomains:\n- domain: loadshare.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/loadshare/security/loadshare-domain-security.yml
summary_line: TLSv1.3
tags:
- Logistics
- Freight
- Green Tech
- Platform
---
