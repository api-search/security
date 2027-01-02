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
  domain: chinac.com
  spf: true
hosts:
- host: chinac.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: 归源人工智能 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 归源人工智能, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: 归源人工智能
provider_slug: chinaccom
slug: chinaccom-domain-security
source_filename: chinaccom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: chinac.com\n  https: false\ndomains:\n- domain: chinac.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/chinaccom/security/chinaccom-domain-security.yml
summary_line: DMARC
tags:
- Company
---
