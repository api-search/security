---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: hivebrite.io
  spf: false
hosts:
- cert_expires: Jan 20 12:50:42 2027 GMT
  host: hivebrite.io
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hivebrite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hivebrite, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Hivebrite
provider_slug: hivebrite
slug: hivebrite-domain-security
source_filename: hivebrite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hivebrite.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 20 12:50:42 2027 GMT\n  hsts: null\ndomains:\n- domain: hivebrite.io\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hivebrite/security/hivebrite-domain-security.yml
summary_line: TLSv1.3
tags:
- Community Platform
- Artificial Intelligence
- Integration
- Mobile App
- Membership
- Event
- Mentoring
- Analytics
---
