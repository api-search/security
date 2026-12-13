---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: inoviasolutions.com
  spf: true
hosts:
- cert_expires: Jan  1 23:49:42 2027 GMT
  host: www.inoviasolutions.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: INOVIA Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for INOVIA Solutions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: INOVIA Solutions
provider_slug: inovia-solutions
slug: inovia-solutions-domain-security
source_filename: inovia-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.inoviasolutions.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  1 23:49:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: inoviasolutions.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/inovia-solutions/security/inovia-solutions-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Compliance
- Consulting
- Regulatory
- Services
- Business
---
