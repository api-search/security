---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: combinehealth.ai
  spf: true
hosts:
- cert_expires: Jan 26 22:14:56 2027 GMT
  host: www.combinehealth.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: CombineHealth Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CombineHealth, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: CombineHealth
provider_slug: combinehealth
slug: combinehealth-domain-security
source_filename: combinehealth-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.combinehealth.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 22:14:56 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: combinehealth.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/combinehealth/security/combinehealth-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Revenue Cycle Management
- Healthcare AI
- Coding Automation
- Claim Management
- Denial Management
- Provider Billing
---
