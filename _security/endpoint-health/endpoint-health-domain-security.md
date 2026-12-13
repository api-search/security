---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-01'
    published: false
  dnssec: false
  domain: godaddysites.com
  spf: true
hosts:
- host: endpointhealth.godaddysites.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Endpoint Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Endpoint Health, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Endpoint Health
provider_slug: endpoint-health
slug: endpoint-health-domain-security
source_filename: endpoint-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: endpointhealth.godaddysites.com\n  https: false\ndomains:\n- domain: godaddysites.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-01'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/endpoint-health/security/endpoint-health-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Liquidity Programs
- Investment Platform
- Data Intelligence
- Settlement
- Capital Solutions
- Private Markets
---
