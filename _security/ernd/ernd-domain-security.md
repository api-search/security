---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: ernd.ai
  spf: true
hosts:
- cert_expires: Feb  1 18:21:09 2027 GMT
  host: ernd.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ernd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ernd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: ernd
provider_slug: ernd
slug: ernd-domain-security
source_filename: ernd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ernd.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 18:21:09 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: ernd.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ernd/security/ernd-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Credit Cards
- Corporate Cards
- Rewards
- Artificial Intelligence
- Payments
---
