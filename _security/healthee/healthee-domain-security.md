---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: healthee.com
  spf: true
hosts:
- cert_expires: Feb 22 15:10:54 2027 GMT
  host: healthee.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Healthee Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Healthee, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Healthee
provider_slug: healthee
slug: healthee-domain-security
source_filename: healthee-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: healthee.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 15:10:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: healthee.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/healthee/security/healthee-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Healthcare
- Benefits
- Navigation
---
