---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: slidesfly.com
  spf: true
hosts:
- cert_expires: Jan  5 08:15:30 2027 GMT
  host: slidesfly.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: slidesfly-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for slidesfly-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: slidesfly-com
provider_slug: slidesfly-com
slug: slidesfly-com-domain-security
source_filename: slidesfly-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: slidesfly.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 08:15:30 2027 GMT\n  hsts: null\ndomains:\n- domain: slidesfly.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/slidesfly-com/security/slidesfly-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
---
