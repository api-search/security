---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-20'
    published: false
  dnssec: true
  domain: phersa.com
  spf: true
hosts:
- cert_expires: Jan  5 01:27:44 2027 GMT
  host: phersa.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Phersa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Phersa, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Phersa
provider_slug: phersa-com
slug: phersa-com-domain-security
source_filename: phersa-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: phersa.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 01:27:44 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: phersa.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/phersa-com/security/phersa-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- Platform
- Video
- Monetization
- Social Media
---
