---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: globalvia.com
  spf: true
hosts:
- host: globalvia.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Globalvia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Globalvia, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Globalvia
provider_slug: globalvia
slug: globalvia-domain-security
source_filename: globalvia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: globalvia.com\n  https: false\ndomains:\n- domain: globalvia.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/globalvia/security/globalvia-domain-security.yml
summary_line: DMARC
tags:
- Company
---
