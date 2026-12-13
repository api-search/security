---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: runekist.com
  spf: false
hosts:
- cert_expires: Jan 19 20:10:54 2027 GMT
  host: runekist.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Runekist Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Runekist, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Runekist
provider_slug: runekist-com
slug: runekist-com-domain-security
source_filename: runekist-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: runekist.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 20:10:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: runekist.com\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/runekist-com/security/runekist-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Gaming
- Clan Management
- Analytics
- Tools
- Multi-language
---
