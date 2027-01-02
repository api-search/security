---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: xingyungroup.com
  spf: true
hosts:
- cert_expires: Mar  7 06:20:22 2027 GMT
  host: xingyungroup.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 行云集团 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 行云集团, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: 行云集团
provider_slug: xingyungroup-com
slug: xingyungroup-com-domain-security
source_filename: xingyungroup-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: xingyungroup.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 06:20:22 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: xingyungroup.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/xingyungroup-com/security/xingyungroup-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- B2B
- Global Trade
- Logistics
- Digital Supply Chain
---
