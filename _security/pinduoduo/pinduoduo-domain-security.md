---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: pinduoduo.com
  spf: true
hosts:
- cert_expires: Mar 11 23:59:59 2027 GMT
  host: pinduoduo.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Pinduoduo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pinduoduo, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Pinduoduo
provider_slug: pinduoduo
slug: pinduoduo-domain-security
source_filename: pinduoduo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pinduoduo.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 11 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: pinduoduo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pinduoduo/security/pinduoduo-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Technology
- E-Commerce
- Marketplace
- Retail
- Social Commerce
- China
---
