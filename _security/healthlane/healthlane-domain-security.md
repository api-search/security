---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: healthlane.co
  spf: true
hosts:
- host: healthlane.co
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Healthlane Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Healthlane, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Healthlane
provider_slug: healthlane
slug: healthlane-domain-security
source_filename: healthlane-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: healthlane.co\n  https: false\ndomains:\n- domain: healthlane.co\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/healthlane/security/healthlane-domain-security.yml
summary_line: DMARC
tags:
- Company
- Healthcare
- Digital Health
- Preventive Health
- Consumer Health Services
- Africa
- Nigeria
---
