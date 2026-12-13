---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: boltapp.com
  spf: true
hosts:
- cert_expires: Feb 21 09:19:24 2027 GMT
  host: boltapp.com
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Bolt Financial Software Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Bolt Financial Software, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Bolt Financial Software
provider_slug: bolt-financial-software
slug: bolt-financial-software-domain-security
source_filename: bolt-financial-software-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: boltapp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 09:19:24 2027 GMT\n  hsts: null\ndomains:\n- domain: boltapp.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bolt-financial-software/security/bolt-financial-software-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
---
