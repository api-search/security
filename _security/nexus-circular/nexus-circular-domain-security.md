---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: nexuscircular.com
  spf: true
hosts:
- host: nexuscircular.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nexus Circular Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nexus Circular, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Nexus Circular
provider_slug: nexus-circular
slug: nexus-circular-domain-security
source_filename: nexus-circular-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nexuscircular.com\n  https: false\ndomains:\n- domain: nexuscircular.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nexus-circular/security/nexus-circular-domain-security.yml
summary_line: DMARC
tags:
- Company
- Recycling
- Plastics
- Sustainability
- Technology
- Circular Economy
---
