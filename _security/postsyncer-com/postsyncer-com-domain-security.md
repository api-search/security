---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: postsyncer.com
  spf: true
hosts:
- cert_expires: Feb 13 14:23:04 2027 GMT
  host: postsyncer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: PostSyncer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PostSyncer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: PostSyncer
provider_slug: postsyncer-com
slug: postsyncer-com-domain-security
source_filename: postsyncer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: postsyncer.com\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb 13 14:23:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: postsyncer.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/postsyncer-com/security/postsyncer-com-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Social Media
- Scheduling
- Automation
- Marketing
---
