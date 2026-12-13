---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: autoleap.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: myautoleap.com
  spf: true
hosts:
- cert_expires: Feb  1 07:50:18 2027 GMT
  host: autoleap.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 13 13:55:15 2027 GMT
  host: developers.myautoleap.com
  hsts: null
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  6 23:59:59 2027 GMT
  host: partnerapi.myautoleap.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: AutoLeap Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AutoLeap, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AutoLeap
provider_slug: autoleap
slug: autoleap-domain-security
source_filename: autoleap-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: autoleap.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 07:50:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.myautoleap.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 13 13:55:15 2027 GMT\n  hsts: null\n- host: partnerapi.myautoleap.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  6 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: autoleap.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: myautoleap.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/autoleap/security/autoleap-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Auto Repair
- Shop Management
- Automotive
- Partner API
- Vertical SaaS
---
