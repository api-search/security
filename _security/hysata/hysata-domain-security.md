---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-04'
    published: false
  dnssec: false
  domain: hysata.com
  spf: true
hosts:
- host: hysata.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hysata Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hysata, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Hysata
provider_slug: hysata
slug: hysata-domain-security
source_filename: hysata-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: hysata.com\n  https: false\ndomains:\n- domain: hysata.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-04'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hysata/security/hysata-domain-security.yml
summary_line: DMARC
tags:
- Energy
- Green Hydrogen
- Electrolysers
- Manufacturing
- Australia
---
