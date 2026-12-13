---
description: ''
domains:
- caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "godaddy.com"
  - 0 issue "sectigo.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: false
  domain: growsari.com
  spf: true
hosts:
- host: growsari.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: GrowSari Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for GrowSari, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: GrowSari
provider_slug: growsari
slug: growsari-domain-security
source_filename: growsari-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: growsari.com\n  https: false\ndomains:\n- domain: growsari.com\n  dnssec: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"godaddy.com\"\n  - 0 issue \"sectigo.com\"\n  - 0 issuewild \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/growsari/security/growsari-domain-security.yml
summary_line: DMARC
tags:
- Company
- Retail
- Philippines
- Mobile App
- Super App
---
