---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: repofold.dev
  spf: false
hosts:
- host: repofold.dev
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: repofold-dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for repofold-dev, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: repofold-dev
provider_slug: repofold-dev
slug: repofold-dev-domain-security
source_filename: repofold-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: repofold.dev\n  https: false\ndomains:\n- domain: repofold.dev\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/repofold-dev/security/repofold-dev-domain-security.yml
summary_line: DMARC
tags:
- Company
---
