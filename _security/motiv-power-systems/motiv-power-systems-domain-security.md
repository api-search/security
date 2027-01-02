---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: motivps.com
  spf: true
hosts:
- host: www.motivps.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Motiv Power Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Motiv Power Systems, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Motiv Power Systems
provider_slug: motiv-power-systems
slug: motiv-power-systems-domain-security
source_filename: motiv-power-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.motivps.com\n  https: false\ndomains:\n- domain: motivps.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/motiv-power-systems/security/motiv-power-systems-domain-security.yml
summary_line: DMARC
tags:
- Company
---
