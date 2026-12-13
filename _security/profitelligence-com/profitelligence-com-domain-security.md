---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-21'
    published: false
  dnssec: false
  domain: profitelligence.com
  spf: true
hosts:
- host: profitelligence.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: profitelligence-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for profitelligence-com, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: profitelligence-com
provider_slug: profitelligence-com
slug: profitelligence-com-domain-security
source_filename: profitelligence-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: profitelligence.com\n  https: false\ndomains:\n- domain: profitelligence.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-21'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/profitelligence-com/security/profitelligence-com-domain-security.yml
summary_line: DMARC
tags:
- Company
---
