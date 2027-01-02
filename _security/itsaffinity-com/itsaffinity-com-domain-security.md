---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: itsaffinity.com
  spf: true
hosts:
- cert_expires: Feb 11 05:52:03 2027 GMT
  host: itsaffinity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Affinity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Affinity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Affinity
provider_slug: itsaffinity-com
slug: itsaffinity-com-domain-security
source_filename: itsaffinity-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: itsaffinity.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 05:52:03 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: itsaffinity.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/itsaffinity-com/security/itsaffinity-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Compliance
- Learning
- Policy Management
- Training
- Artificial Intelligence
- Risk Management
- Human Resources
---
