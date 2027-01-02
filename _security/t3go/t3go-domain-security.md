---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: t3go.cn
  spf: true
hosts:
- cert_expires: May 14 23:59:59 2027 GMT
  host: t3go.cn
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: T3Go Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for T3Go, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: T3Go
provider_slug: t3go
slug: t3go-domain-security
source_filename: t3go-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: t3go.cn\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: May 14 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: t3go.cn\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/t3go/security/t3go-domain-security.yml
summary_line: TLSv1.2
tags:
- Company
---
