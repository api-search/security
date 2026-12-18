---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: decodahealth.com
  spf: true
hosts:
- cert_expires: Mar  7 01:29:28 2027 GMT
  host: decodahealth.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Decoda Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Decoda Health, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Decoda Health
provider_slug: decoda-health
slug: decoda-health-domain-security
source_filename: decoda-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: decodahealth.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 01:29:28 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: decodahealth.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/decoda-health/security/decoda-health-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Healthcare
- EMR
- Electronic Medical Records
- Practice Management
- Medical Spas
- Elective Care
- Artificial Intelligence
- Y Combinator
---
