---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: false
  domain: kaya-care.com
  spf: true
hosts:
- cert_expires: Apr  3 05:14:04 2027 GMT
  host: kaya-care.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Kaya Care Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kaya Care, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kaya Care
provider_slug: kaya-care
slug: kaya-care-domain-security
source_filename: kaya-care-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kaya-care.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  3 05:14:04 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kaya-care.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaya-care/security/kaya-care-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Community
- Supported Living
- United Kingdom
- CIC
---
