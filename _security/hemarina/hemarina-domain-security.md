---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-03'
    published: false
  dnssec: true
  domain: hemarina.com
  spf: true
hosts:
- host: www.hemarina.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hemarina Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hemarina, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Hemarina
provider_slug: hemarina
slug: hemarina-domain-security
source_filename: hemarina-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.hemarina.com\n  https: false\ndomains:\n- domain: hemarina.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-03'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/hemarina/security/hemarina-domain-security.yml
summary_line: DNSSEC · DMARC
tags:
- Company
---
