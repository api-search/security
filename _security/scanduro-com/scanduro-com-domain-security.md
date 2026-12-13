---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:abuse@unislate.com"
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scanduro.com
  spf: true
hosts:
- cert_expires: Feb 19 09:32:59 2027 GMT
  host: scanduro.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scanduro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scanduro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Scanduro
provider_slug: scanduro-com
slug: scanduro-com-domain-security
source_filename: scanduro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scanduro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 09:32:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scanduro.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:abuse@unislate.com\"\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scanduro-com/security/scanduro-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- QR Codes
- Print
- Analytics
- Software-as-a-Service
---
