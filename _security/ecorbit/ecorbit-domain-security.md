---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-15'
    published: false
  dnssec: false
  domain: ecorbit.com
  spf: true
hosts:
- host: ecorbit.com
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ecorbit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ecorbit, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Ecorbit
provider_slug: ecorbit
slug: ecorbit-domain-security
source_filename: ecorbit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ecorbit.com\n  https: false\ndomains:\n- domain: ecorbit.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecorbit/security/ecorbit-domain-security.yml
summary_line: DMARC
tags:
- Company
---
