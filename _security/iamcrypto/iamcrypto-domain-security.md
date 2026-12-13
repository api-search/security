---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: iamcrypto.com
  spf: true
hosts:
- cert_expires: Jan 30 16:13:48 2027 GMT
  host: iamcrypto.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: IamCrypto Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IamCrypto, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: IamCrypto
provider_slug: iamcrypto
slug: iamcrypto-domain-security
source_filename: iamcrypto-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: iamcrypto.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 16:13:48 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: iamcrypto.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/iamcrypto/security/iamcrypto-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Telecommunications
- Web3
- Fintech
- Identity
---
