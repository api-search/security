---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-13'
    published: false
  dnssec: false
  domain: cooperconsumerhealth.eu
  spf: true
hosts:
- host: cooperconsumerhealth.eu
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Cooper Consumer Health Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Cooper Consumer Health, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Cooper Consumer Health
provider_slug: cooper-consumer-health
slug: cooper-consumer-health-domain-security
source_filename: cooper-consumer-health-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cooperconsumerhealth.eu\n  https: false\ndomains:\n- domain: cooperconsumerhealth.eu\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-13'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/cooper-consumer-health/security/cooper-consumer-health-domain-security.yml
summary_line: no transport/DNS hardening detected
tags:
- Company
---
