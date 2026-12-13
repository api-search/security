---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: lingo.com
  spf: true
hosts:
- cert_expires: May  6 17:13:28 2027 GMT
  host: www.lingo.com
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lingo Telecom Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lingo Telecom, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Lingo Telecom
provider_slug: lingo
slug: lingo-domain-security
source_filename: lingo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.lingo.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May  6 17:13:28 2027 GMT\n  hsts: false\ndomains:\n- domain: lingo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lingo/security/lingo-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Business Communications
- Connectivity
- Security
- Tech Support
- Broadband
- Cloud Phone
- SD-WAN
- Managed Service
---
