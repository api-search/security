---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: jeli.bio
  spf: false
hosts:
- cert_expires: Feb  7 17:27:51 2027 GMT
  host: jeli.bio
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jeli Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jeli, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Jeli
provider_slug: jeli
slug: jeli-domain-security
source_filename: jeli-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jeli.bio\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 17:27:51 2027 GMT\n  hsts: false\ndomains:\n- domain: jeli.bio\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jeli/security/jeli-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Incident Management
- Post-Incident-Review
- Collaboration
- AI-assisted
---
