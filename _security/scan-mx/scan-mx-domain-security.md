---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: true
  domain: scan.mx
  spf: true
hosts:
- cert_expires: Jan 31 23:15:53 2027 GMT
  host: scan.mx
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: scan.mx Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for scan.mx, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: scan.mx
provider_slug: scan-mx
slug: scan-mx-domain-security
source_filename: scan-mx-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scan.mx\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 23:15:53 2027 GMT\n  hsts: false\ndomains:\n- domain: scan.mx\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scan-mx/security/scan-mx-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Email
- Authentication
- Security
- DNS
- Free
---
