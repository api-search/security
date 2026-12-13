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
  domain: pickadate.net
  spf: true
hosts:
- cert_expires: Jan 23 20:41:44 2027 GMT
  host: pickadate.net
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pickadate.net Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pickadate.net, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Pickadate.net
provider_slug: pickadate-net
slug: pickadate-net-domain-security
source_filename: pickadate-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pickadate.net\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 20:41:44 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: pickadate.net\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-20'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pickadate-net/security/pickadate-net-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Scheduling
- Open Source
- European
- Privacy
---
