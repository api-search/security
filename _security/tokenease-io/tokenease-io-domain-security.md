---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-26'
    published: false
  dnssec: true
  domain: tokenease.io
  spf: true
hosts:
- host: tokenease.io
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: tokenease-io Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for tokenease-io, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: tokenease-io
provider_slug: tokenease-io
slug: tokenease-io-domain-security
source_filename: tokenease-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tokenease.io\n  https: false\ndomains:\n- domain: tokenease.io\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-26'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tokenease-io/security/tokenease-io-domain-security.yml
summary_line: DNSSEC
tags:
- Company
---
