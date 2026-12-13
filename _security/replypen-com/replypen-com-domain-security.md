---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: replypen.com
  spf: true
hosts:
- cert_expires: Dec 28 05:31:47 2026 GMT
  host: replypen.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ReplyPen Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReplyPen, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ReplyPen
provider_slug: replypen-com
slug: replypen-com-domain-security
source_filename: replypen-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: replypen.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 28 05:31:47 2026 GMT\n  hsts: false\ndomains:\n- domain: replypen.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/replypen-com/security/replypen-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Email
- Customer Service
- Software-as-a-Service
- Productivity
---
