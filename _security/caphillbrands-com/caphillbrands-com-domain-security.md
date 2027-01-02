---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: caphillbrands.com
  spf: false
hosts:
- cert_expires: Feb 24 14:01:41 2027 GMT
  host: www.caphillbrands.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cap Hill Brands Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cap Hill Brands, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: Cap Hill Brands
provider_slug: caphillbrands-com
slug: caphillbrands-com-domain-security
source_filename: caphillbrands-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.caphillbrands.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 14:01:41 2027 GMT\n  hsts: false\ndomains:\n- domain: caphillbrands.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/caphillbrands-com/security/caphillbrands-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
