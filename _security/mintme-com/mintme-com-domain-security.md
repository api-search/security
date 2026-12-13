---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: mintme.com
  spf: true
hosts:
- cert_expires: Jan  9 19:15:15 2027 GMT
  host: www.mintme.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MintMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MintMe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: MintMe
provider_slug: mintme-com
slug: mintme-com-domain-security
source_filename: mintme-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mintme.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  9 19:15:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mintme.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mintme-com/security/mintme-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- Exchange
- Token Creation
---
