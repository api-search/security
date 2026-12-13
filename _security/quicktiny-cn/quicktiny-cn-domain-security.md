---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: quicktiny.cn
  spf: true
hosts:
- cert_expires: Feb  2 19:52:33 2027 GMT
  host: quicktiny.cn
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 杭州瞬微网络科技有限公司 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 杭州瞬微网络科技有限公司, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 杭州瞬微网络科技有限公司
provider_slug: quicktiny-cn
slug: quicktiny-cn-domain-security
source_filename: quicktiny-cn-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: quicktiny.cn\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  2 19:52:33 2027 GMT\n  hsts: false\ndomains:\n- domain: quicktiny.cn\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quicktiny-cn/security/quicktiny-cn-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
---
