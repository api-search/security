---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: nestio.com
  spf: true
hosts:
- cert_expires: Feb 15 20:18:06 2027 GMT
  host: www.nestio.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nestio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nestio, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Nestio
provider_slug: nestio
slug: nestio-domain-security
source_filename: nestio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.nestio.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 20:18:06 2027 GMT\n  hsts: false\ndomains:\n- domain: nestio.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nestio/security/nestio-domain-security.yml
summary_line: TLSv1.3
tags:
- Resident Portal
- Payments
- Service Requests
- Pet documentation
- Emergency Contacts
- Move‑in checklist
- Mobile App
---
