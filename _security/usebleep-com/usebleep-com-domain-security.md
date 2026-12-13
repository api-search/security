---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-27'
    published: false
  dnssec: false
  domain: usebleep.com
  spf: true
hosts:
- cert_expires: Feb  6 12:14:52 2027 GMT
  host: usebleep.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bleep Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bleep, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Bleep
provider_slug: usebleep-com
slug: usebleep-com-domain-security
source_filename: usebleep-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usebleep.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 12:14:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: usebleep.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-27'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usebleep-com/security/usebleep-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Workforce
- Operations Automation
- Logistics
- Procurement
- BPO
- Sales support
- Slack Integration
- Workflow Automation
---
