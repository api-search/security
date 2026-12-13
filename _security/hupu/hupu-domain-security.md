---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: hupu.com
  spf: true
hosts:
- cert_expires: Jun  3 23:59:59 2027 GMT
  host: www.hupu.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 虎扑体育 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 虎扑体育, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 虎扑体育
provider_slug: hupu
slug: hupu-domain-security
source_filename: hupu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hupu.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: hupu.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hupu/security/hupu-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Sports
- Media
- Community
- China
---
