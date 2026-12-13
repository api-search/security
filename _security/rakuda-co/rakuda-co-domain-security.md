---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: rakuda.co
  spf: false
hosts:
- cert_expires: Jan 12 09:13:53 2027 GMT
  host: rakuda.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rakuda Co. Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rakuda Co., probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Rakuda Co.
provider_slug: rakuda-co
slug: rakuda-co-domain-security
source_filename: rakuda-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rakuda.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 12 09:13:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: rakuda.co\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rakuda-co/security/rakuda-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CRM
- Applicant Tracking
- AI Platform
- B2B SaaS
---
