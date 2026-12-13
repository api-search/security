---
description: ''
domains:
- caa: []
  dmarc: false
  dnssec: false
  domain: clearbrief.com
  spf: true
hosts:
- cert_expires: May  9 23:59:59 2027 GMT
  host: clearbrief.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Clearbrief Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clearbrief, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Clearbrief
provider_slug: clearbrief
slug: clearbrief-domain-security
source_filename: clearbrief-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-10-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clearbrief.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  9 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: clearbrief.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n"
source_yaml_url: https://artifacts.apis.io/clearbrief/security/clearbrief-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Legal Tech
- Artificial Intelligence
- Document Automation
- Citation Checking
- Microsoft Word
---
