---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: blue-mobile.com
  spf: true
hosts:
- cert_expires: Jan 19 00:14:43 2027 GMT
  host: blue-mobile.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Blue Mobile Limited Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blue Mobile Limited, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Blue Mobile Limited
provider_slug: blue-mobile-limited
slug: blue-mobile-limited-domain-security
source_filename: blue-mobile-limited-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: blue-mobile.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 00:14:43 2027 GMT\n  hsts: false\ndomains:\n- domain: blue-mobile.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blue-mobile-limited/security/blue-mobile-limited-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
