---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: megatronix.com
  spf: true
hosts:
- cert_expires: Jan 27 03:32:33 2027 GMT
  host: www.megatronix.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Megatronix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Megatronix, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Megatronix
provider_slug: megatronix
slug: megatronix-domain-security
source_filename: megatronix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.megatronix.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jan 27 03:32:33 2027 GMT\n  hsts: false\ndomains:\n- domain: megatronix.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/megatronix/security/megatronix-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
- Artificial Intelligence
- Automotive
- Software
- Domain Control
---
