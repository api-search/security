---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: briefport.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- host: briefport.io
  https: false
  https_record:
    present: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: BriefPort Agent Delivery Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BriefPort Agent Delivery, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=none).'
provider_name: BriefPort Agent Delivery
provider_slug: briefport-io
slug: briefport-io-domain-security
source_filename: briefport-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: briefport.io\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: briefport.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/briefport-io/security/briefport-io-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- MCP
- AI Agents
- Coding Agents
- Requirements
- Software Delivery
---
