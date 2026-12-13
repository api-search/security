---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: enstack.com
  spf: true
hosts:
- cert_expires: Feb  2 18:12:29 2027 GMT
  host: help.enstack.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Enstack Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enstack, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Enstack
provider_slug: enstack
slug: enstack-domain-security
source_filename: enstack-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: help.enstack.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 18:12:29 2027 GMT\n  hsts: null\ndomains:\n- domain: enstack.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/enstack/security/enstack-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
