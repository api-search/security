---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: truthsuite.com
  spf: false
hosts:
- host: truthsuite.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: DataSuite Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataSuite, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: DataSuite
provider_slug: datasuite
slug: datasuite-domain-security
source_filename: datasuite-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: truthsuite.com\n  https: false\ndomains:\n- domain: truthsuite.com\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datasuite/security/datasuite-domain-security.yml
summary_line: DMARC
tags:
- Company
- Datasets
- Data Management
- Machine Learning
- Generative AI
- Developer Tools
- Artificial Intelligence
---
