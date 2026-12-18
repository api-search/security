---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: elevatepay.co
  spf: true
hosts:
- cert_expires: Feb 27 15:01:50 2027 GMT
  host: www.elevatepay.co
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Elevate Pay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elevate Pay, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Elevate Pay
provider_slug: elevate-formerly-bloom
slug: elevate-formerly-bloom-domain-security
source_filename: elevate-formerly-bloom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.elevatepay.co\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 15:01:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: elevatepay.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elevate-formerly-bloom/security/elevate-formerly-bloom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Banking
- Payments
- Freelancers
- Remote Work
- Cross-Border Payments
---
