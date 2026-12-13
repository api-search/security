---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: whatevertrips.com
  spf: false
hosts:
- cert_expires: Feb  5 11:51:21 2027 GMT
  host: whatevertrips.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: WhateverTrips Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WhateverTrips, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: WhateverTrips
provider_slug: whatevertrips-com
slug: whatevertrips-com-domain-security
source_filename: whatevertrips-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: whatevertrips.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 11:51:21 2027 GMT\n  hsts: false\ndomains:\n- domain: whatevertrips.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/whatevertrips-com/security/whatevertrips-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Travel
- Flights
- Trip Planner
- Multi‑city
- Open Source
---
