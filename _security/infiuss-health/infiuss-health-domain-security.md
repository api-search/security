---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: infiuss.com
  spf: true
hosts:
- cert_expires: Feb  4 18:03:57 2027 GMT
  host: infiuss.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Infiuss Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Infiuss Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Infiuss Health
provider_slug: infiuss-health
slug: infiuss-health-domain-security
source_filename: infiuss-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: infiuss.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 18:03:57 2027 GMT\n  hsts: false\ndomains:\n- domain: infiuss.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/infiuss-health/security/infiuss-health-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Health Tech
- Digital Twin
- Clinical Trials
- Software-as-a-Service
---
