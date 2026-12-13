---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: true
  domain: blogo.ai
  spf: true
hosts:
- cert_expires: Feb  5 17:06:15 2027 GMT
  host: www.blogo.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Blogo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Blogo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Blogo
provider_slug: blogo
slug: blogo-domain-security
source_filename: blogo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.blogo.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 17:06:15 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: blogo.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/blogo/security/blogo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Content
- Marketing
- B2B
- Automation
- Company
---
