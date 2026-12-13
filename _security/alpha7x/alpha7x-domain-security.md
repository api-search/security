---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: true
  domain: alpha7x.com
  spf: true
hosts:
- cert_expires: Feb  8 01:24:38 2027 GMT
  host: alpha7x.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Alpha7X Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alpha7X, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Alpha7X
provider_slug: alpha7x
slug: alpha7x-domain-security
source_filename: alpha7x-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alpha7x.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 01:24:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: alpha7x.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alpha7x/security/alpha7x-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
---
