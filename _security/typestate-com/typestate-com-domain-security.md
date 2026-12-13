---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: typestate.com
  spf: false
hosts:
- cert_expires: Feb 25 00:26:59 2027 GMT
  host: typestate.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Typestate Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Typestate, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Typestate
provider_slug: typestate-com
slug: typestate-com-domain-security
source_filename: typestate-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: typestate.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 00:26:59 2027 GMT\n  hsts: false\ndomains:\n- domain: typestate.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/typestate-com/security/typestate-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Backend
- Platform
- Automation
- Low-Code
---
