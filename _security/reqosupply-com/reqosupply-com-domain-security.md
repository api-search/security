---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: reqosupply.com
  spf: true
hosts:
- cert_expires: Feb 17 10:13:59 2027 GMT
  host: reqosupply.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cintra Supply Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cintra Supply, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Cintra Supply
provider_slug: reqosupply-com
slug: reqosupply-com-domain-security
source_filename: reqosupply-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reqosupply.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 10:13:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: reqosupply.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reqosupply-com/security/reqosupply-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Wholesale
- Industrial Supply
- Procurement
- B2B
- United States
---
