---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: spanly.com
  spf: false
hosts:
- cert_expires: Jan 26 14:19:36 2027 GMT
  host: spanly.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: spanly-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for spanly-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: spanly-com
provider_slug: spanly-com
slug: spanly-com-domain-security
source_filename: spanly-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spanly.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 14:19:36 2027 GMT\n  hsts: null\ndomains:\n- domain: spanly.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spanly-com/security/spanly-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
