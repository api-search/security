---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: hudu.com
  spf: true
hosts:
- cert_expires: Jan 13 04:09:34 2027 GMT
  host: www.hudu.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hudu Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hudu, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hudu
provider_slug: hudu
slug: hudu-domain-security
source_filename: hudu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hudu.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 04:09:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: hudu.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hudu/security/hudu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- IT Documentation
- Asset Management
- Knowledge Base
---
