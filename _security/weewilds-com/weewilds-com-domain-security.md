---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: weewilds.com
  spf: true
hosts:
- cert_expires: Feb 13 06:25:35 2027 GMT
  host: weewilds.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wee Wilds Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wee Wilds, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wee Wilds
provider_slug: weewilds-com
slug: weewilds-com-domain-security
source_filename: weewilds-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: weewilds.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:25:35 2027 GMT\n  hsts: false\ndomains:\n- domain: weewilds.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/weewilds-com/security/weewilds-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Glamping
- Tourism
- Scotland
- Accommodation
---
