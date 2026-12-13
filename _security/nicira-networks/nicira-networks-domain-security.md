---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: nicira.com
  spf: false
hosts:
- host: nicira.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Nicira Networks Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Nicira Networks, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: Nicira Networks
provider_slug: nicira-networks
slug: nicira-networks-domain-security
source_filename: nicira-networks-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nicira.com\n  https: false\ndomains:\n- domain: nicira.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nicira-networks/security/nicira-networks-domain-security.yml
summary_line: DMARC
tags:
- Company
- Infrastructure
- Networking
- Software Defined Networking
- Network Virtualization
- SDN
- Open Flow
- Acquired
---
