---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: onci.com
  spf: true
hosts:
- host: onci.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Onci Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Onci, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Onci
provider_slug: onci
slug: onci-domain-security
source_filename: onci-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: onci.com\n  https: false\ndomains:\n- domain: onci.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/onci/security/onci-domain-security.yml
summary_line: DMARC
tags:
- Company
---
