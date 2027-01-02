---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: impractical.ai
  spf: false
hosts:
- cert_expires: Feb  6 15:50:19 2027 GMT
  host: impractical.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Impractical Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Impractical, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Impractical
provider_slug: impractical
slug: impractical-domain-security
source_filename: impractical-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: impractical.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 15:50:19 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: impractical.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/impractical/security/impractical-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Motion Graphics
- Video Generation
- Content Creation
---
