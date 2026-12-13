---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: funneloperations.com
  spf: false
hosts:
- cert_expires: Feb 11 13:34:07 2027 GMT
  host: funneloperations.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Funnel Operations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Funnel Operations, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Funnel Operations
provider_slug: funneloperations
slug: funneloperations-domain-security
source_filename: funneloperations-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: funneloperations.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 13:34:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: funneloperations.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/funneloperations/security/funneloperations-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Booking
- Beauty
- Software-as-a-Service
- Scheduling
---
