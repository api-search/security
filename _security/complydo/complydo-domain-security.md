---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: complydo.io
  spf: true
hosts:
- cert_expires: Jan 19 09:05:17 2027 GMT
  host: www.complydo.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ComplyDo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ComplyDo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: ComplyDo
provider_slug: complydo
slug: complydo-domain-security
source_filename: complydo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.complydo.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 09:05:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: complydo.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/complydo/security/complydo-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Software-as-a-Service
- Compliance
- Regulatory
- Automation
---
