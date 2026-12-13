---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: true
  domain: skulayer.com
  spf: true
hosts:
- cert_expires: Jan  5 16:07:07 2027 GMT
  host: skulayer.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SKULayer Ltd Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SKULayer Ltd, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SKULayer Ltd
provider_slug: skulayer-com
slug: skulayer-com-domain-security
source_filename: skulayer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skulayer.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 16:07:07 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: skulayer.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skulayer-com/security/skulayer-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- E-Commerce
- Feed Optimization
- Artificial Intelligence
- Retail
---
