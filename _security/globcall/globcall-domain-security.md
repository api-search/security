---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: globcall.com
  spf: true
hosts:
- cert_expires: Jan 11 23:11:56 2027 GMT
  host: globcall.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GlobCall Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GlobCall, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: GlobCall
provider_slug: globcall
slug: globcall-domain-security
source_filename: globcall-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: globcall.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 23:11:56 2027 GMT\n  hsts: false\ndomains:\n- domain: globcall.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/globcall/security/globcall-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- VoIP
- Artificial Intelligence
- Communications
- International Calling
- Business
---
