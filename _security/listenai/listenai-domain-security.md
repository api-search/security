---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: listenai.com
  spf: true
hosts:
- cert_expires: Jan  3 23:59:59 2027 GMT
  host: www.listenai.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 安徽聆思智能科技有限公司 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 安徽聆思智能科技有限公司, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: 安徽聆思智能科技有限公司
provider_slug: listenai
slug: listenai-domain-security
source_filename: listenai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.listenai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  3 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: listenai.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/listenai/security/listenai-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
---
