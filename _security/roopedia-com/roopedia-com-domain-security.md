---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: roopedia.com
  spf: true
hosts:
- cert_expires: Feb  4 22:47:16 2027 GMT
  host: roopedia.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Roopedia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Roopedia, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Roopedia
provider_slug: roopedia-com
slug: roopedia-com-domain-security
source_filename: roopedia-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: roopedia.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 22:47:16 2027 GMT\n  hsts: false\ndomains:\n- domain: roopedia.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/roopedia-com/security/roopedia-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
