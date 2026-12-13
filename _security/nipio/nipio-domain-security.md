---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: nip.io
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: sslip.io
  spf: true
hosts:
- cert_expires: Feb 21 00:27:51 2027 GMT
  host: nip.io
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 21 17:40:54 2027 GMT
  host: sslip.io
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: nip.io / sslip.io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for nip.io / sslip.io, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: nip.io / sslip.io
provider_slug: nipio
slug: nipio-domain-security
source_filename: nipio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nip.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 00:27:51 2027 GMT\n  hsts: false\n- host: sslip.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 17:40:54 2027 GMT\n  hsts: false\ndomains:\n- domain: nip.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n- domain: sslip.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nipio/security/nipio-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- DNS
- wildcard dns
- Developer Tools
- Infrastructure
- White Label
- TLS Certificates
- Docker
---
