---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: greendotbioplastics.com
  spf: true
hosts:
- cert_expires: Feb 16 02:03:25 2027 GMT
  host: www.greendotbioplastics.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Green Dot Bioplastics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Green Dot Bioplastics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Green Dot Bioplastics
provider_slug: green-dot-bioplastics
slug: green-dot-bioplastics-domain-security
source_filename: green-dot-bioplastics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.greendotbioplastics.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 02:03:25 2027 GMT\n  hsts: false\ndomains:\n- domain: greendotbioplastics.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/green-dot-bioplastics/security/green-dot-bioplastics-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Bioplastics
- Sustainable
- Materials
- Manufacturing
---
