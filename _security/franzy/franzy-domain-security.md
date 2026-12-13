---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: false
  domain: franzy.com
  spf: true
hosts:
- cert_expires: Jan 29 21:29:11 2027 GMT
  host: franzy.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Franzy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Franzy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Franzy
provider_slug: franzy
slug: franzy-domain-security
source_filename: franzy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: franzy.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 21:29:11 2027 GMT\n  hsts: false\ndomains:\n- domain: franzy.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/franzy/security/franzy-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Franchise
- Marketplace
- Business
- Opportunities
---
