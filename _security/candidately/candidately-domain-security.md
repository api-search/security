---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: true
  domain: candidately.com
  spf: true
hosts:
- cert_expires: Feb 26 03:19:30 2027 GMT
  host: www.candidately.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Candidately Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Candidately, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Candidately
provider_slug: candidately
slug: candidately-domain-security
source_filename: candidately-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.candidately.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 03:19:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: candidately.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/candidately/security/candidately-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Recruiting
- Artificial Intelligence
- Staffing
- Software-as-a-Service
---
