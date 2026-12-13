---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-05'
    published: false
  dnssec: true
  domain: lifemed.com
  spf: true
hosts:
- host: lifemed.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Lifemed Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lifemed, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Lifemed
provider_slug: lifemed
slug: lifemed-domain-security
source_filename: lifemed-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lifemed.com\n  https: false\ndomains:\n- domain: lifemed.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-05'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lifemed/security/lifemed-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
- Pharmacy
- Healthcare
- Long-Term Care
- Northern-California
---
