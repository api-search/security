---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: postdashpro.com
  spf: false
hosts:
- cert_expires: Jan 23 12:05:57 2027 GMT
  host: postdashpro.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PostDashPro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostDashPro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: PostDashPro
provider_slug: postdashpro-com
slug: postdashpro-com-domain-security
source_filename: postdashpro-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postdashpro.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 12:05:57 2027 GMT\n  hsts: false\ndomains:\n- domain: postdashpro.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postdashpro-com/security/postdashpro-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Social Media
- Artificial Intelligence
- Scheduler
- Marketing
- Automation
---
