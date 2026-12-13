---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: resustackapp.com
  spf: true
hosts:
- cert_expires: Jan  9 12:00:05 2027 GMT
  host: resustackapp.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ResuStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ResuStack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: ResuStack
provider_slug: resustackapp-com
slug: resustackapp-com-domain-security
source_filename: resustackapp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: resustackapp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 12:00:05 2027 GMT\n  hsts: false\ndomains:\n- domain: resustackapp.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/resustackapp-com/security/resustackapp-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Resume Builder
- Careers
- Productivity
- Hiring
---
