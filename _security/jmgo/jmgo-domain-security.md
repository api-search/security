---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: jmgo.com
  spf: true
hosts:
- host: jmgo.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Jmgo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jmgo, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Jmgo
provider_slug: jmgo
slug: jmgo-domain-security
source_filename: jmgo-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jmgo.com\n  https: false\ndomains:\n- domain: jmgo.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jmgo/security/jmgo-domain-security.yml
summary_line: DMARC
tags:
- Company
---
