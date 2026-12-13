---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: radiomatic.ai
  spf: true
hosts:
- host: radiomatic.ai
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: radiomatic-ai Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for radiomatic-ai, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: radiomatic-ai
provider_slug: radiomatic-ai
slug: radiomatic-ai-domain-security
source_filename: radiomatic-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: radiomatic.ai\n  https: false\ndomains:\n- domain: radiomatic.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/radiomatic-ai/security/radiomatic-ai-domain-security.yml
summary_line: DMARC
tags:
- Company
---
