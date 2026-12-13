---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: true
  domain: spherity.com
  spf: true
hosts:
- cert_expires: Feb  9 06:38:22 2027 GMT
  host: www.spherity.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spherity Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spherity, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Spherity
provider_slug: spherity
slug: spherity-domain-security
source_filename: spherity-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.spherity.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 06:38:22 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: spherity.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spherity/security/spherity-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Digital Identity
- Decentralized Identity
- Verifiable Credentials
- Compliance
- DSCSA
- Digital Product Passport
- Supply Chain
- Pharmaceuticals
---
