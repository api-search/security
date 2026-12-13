---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: lexxpluss.com
  spf: true
hosts:
- cert_expires: Feb  8 10:57:08 2027 GMT
  host: lexxpluss.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lexxpluss Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lexxpluss, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Lexxpluss
provider_slug: lexxpluss
slug: lexxpluss-domain-security
source_filename: lexxpluss-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lexxpluss.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 10:57:08 2027 GMT\n  hsts: false\ndomains:\n- domain: lexxpluss.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lexxpluss/security/lexxpluss-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Robotics
- Automation
- Industrial
- Logistics
- Manufacturing
---
