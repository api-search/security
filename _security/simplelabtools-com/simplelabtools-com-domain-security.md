---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: simplelabtools.com
  spf: false
hosts:
- cert_expires: Feb  8 13:31:16 2027 GMT
  host: simplelabtools.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Simple Lab Tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Simple Lab Tools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Simple Lab Tools
provider_slug: simplelabtools-com
slug: simplelabtools-com-domain-security
source_filename: simplelabtools-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simplelabtools.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 13:31:16 2027 GMT\n  hsts: false\ndomains:\n- domain: simplelabtools.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplelabtools-com/security/simplelabtools-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Lab Tools
- Free
- Browser-Based
- Wet Lab
- Open Source
---
