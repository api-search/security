---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: false
  domain: ocpmgmt.com
  spf: true
hosts:
- host: ocpmgmt.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Orthopedic Care Partners Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Orthopedic Care Partners, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Orthopedic Care Partners
provider_slug: ocpmgmt
slug: ocpmgmt-domain-security
source_filename: ocpmgmt-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ocpmgmt.com\n  https: false\ndomains:\n- domain: ocpmgmt.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ocpmgmt/security/ocpmgmt-domain-security.yml
summary_line: DMARC
tags:
- Orthopedics
- Healthcare
- Practice Management
- Data Analytics
- Physician Recruitment
---
