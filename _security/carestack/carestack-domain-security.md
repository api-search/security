---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-08'
    published: false
  dnssec: false
  domain: carestack.com
  spf: true
hosts:
- cert_expires: Jan 17 02:40:04 2027 GMT
  host: www.carestack.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  5 11:56:31 2027 GMT
  host: developer.carestack.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CareStack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CareStack, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CareStack
provider_slug: carestack
slug: carestack-domain-security
source_filename: carestack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.carestack.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 17 02:40:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.carestack.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 11:56:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: carestack.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-08'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/carestack/security/carestack-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- Dental
- Practice Management
- Electronic Health Records
- Revenue Cycle Management
- Patient Engagement
- Payments
- Software-as-a-Service
---
