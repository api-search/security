---
description: ''
domains:
- caa: []
  dmarc: true
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: true
  domain: getagency.com
  spf: true
hosts:
- cert_expires: Feb 22 04:42:41 2027 GMT
  host: getagency.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agency Cybersecurity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agency Cybersecurity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present.'
provider_name: Agency Cybersecurity
provider_slug: getagency-com
slug: getagency-com-domain-security
source_filename: getagency-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getagency.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 04:42:41 2027 GMT\n  hsts: false\ndomains:\n- domain: getagency.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getagency-com/security/getagency-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Cybersecurity
- Compliance
- GRC
- SOC 2
- Penetration Testing
- Managed Detection and Response
- vCISO
---
