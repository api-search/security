---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: arintra.com
  spf: true
hosts:
- cert_expires: Mar  9 05:16:07 2027 GMT
  host: www.arintra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Arintra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arintra, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Arintra
provider_slug: arintra
slug: arintra-domain-security
source_filename: arintra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.arintra.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 05:16:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: arintra.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arintra/security/arintra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Medical Coding
- Revenue Cycle Management
- Artificial Intelligence
- Clinical Documentation
---
