---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: circularsolution.net
  spf: false
hosts:
- cert_expires: Feb  8 05:53:15 2027 GMT
  host: circularsolution.net
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Circular Solution Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Circular Solution, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Circular Solution
provider_slug: circular-solution
slug: circular-solution-domain-security
source_filename: circular-solution-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: circularsolution.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 05:53:15 2027 GMT\n  hsts: false\ndomains:\n- domain: circularsolution.net\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/circular-solution/security/circular-solution-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
