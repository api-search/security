---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: zensei.com
  spf: false
hosts:
- cert_expires: Jan 11 19:25:23 2027 GMT
  host: zensei.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Zensei Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Zensei, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Zensei
provider_slug: zensei-com
slug: zensei-com-domain-security
source_filename: zensei-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: zensei.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 19:25:23 2027 GMT\n  hsts: false\ndomains:\n- domain: zensei.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/zensei-com/security/zensei-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Technology
- Finance
- Investment
- Data Analytics
- Platform
---
