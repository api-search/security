---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: baserun.ai
  spf: false
hosts:
- host: baserun.ai
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Baserun Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Baserun, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: Baserun
provider_slug: baserun
slug: baserun-domain-security
source_filename: baserun-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: baserun.ai\n  https: false\ndomains:\n- domain: baserun.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/baserun/security/baserun-domain-security.yml
summary_line: DMARC
tags:
- Company
---
