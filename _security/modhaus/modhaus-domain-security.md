---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: modhaus.com
  spf: false
hosts:
- cert_expires: Feb 21 15:39:24 2027 GMT
  host: www.modhaus.com
  hsts: true
  hsts_max_age: 7889238
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Modhaus Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Modhaus, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Modhaus
provider_slug: modhaus
slug: modhaus-domain-security
source_filename: modhaus-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.modhaus.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:39:24 2027 GMT\n  hsts: true\n  hsts_max_age: 7889238\ndomains:\n- domain: modhaus.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/modhaus/security/modhaus-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Furniture
- Modernist
- Mid-century
- Retail
---
