---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: true
  domain: acc-emotion.com
  spf: true
hosts:
- host: acc-emotion.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Automotive Cells Company Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Automotive Cells Company, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Automotive Cells Company
provider_slug: acc-emotion
slug: acc-emotion-domain-security
source_filename: acc-emotion-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: acc-emotion.com\n  https: false\ndomains:\n- domain: acc-emotion.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/acc-emotion/security/acc-emotion-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
---
