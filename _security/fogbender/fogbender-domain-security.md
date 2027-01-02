---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: fogbender.com
  spf: true
hosts:
- cert_expires: Feb 23 22:33:48 2027 GMT
  host: fogbender.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Fogbender Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fogbender, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Fogbender
provider_slug: fogbender
slug: fogbender-domain-security
source_filename: fogbender-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fogbender.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 22:33:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fogbender.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fogbender/security/fogbender-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Messaging
- Customer Service
- B2B
- Widgets
- Chat
---
