---
description: ''
domains:
- caa: []
  dmarc: true
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: advertising.com
  spf: true
hosts:
- cert_expires: May 19 06:37:22 2027 GMT
  host: advertising.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Advertising.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Advertising.com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present.'
provider_name: Advertising.com
provider_slug: advertisingcom
slug: advertisingcom-domain-security
source_filename: advertisingcom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: advertising.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 19 06:37:22 2027 GMT\n  hsts: false\ndomains:\n- domain: advertising.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/advertisingcom/security/advertisingcom-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Advertising
- Marketing
- Programmatic
- Digital Advertising
- Platform
---
