---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-24'
    published: false
  dnssec: false
  domain: eaudeparis.fr
  spf: true
hosts:
- host: eaudeparis.fr
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Eau de Paris Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Eau de Paris, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Eau de Paris
provider_slug: eau-de-paris
slug: eau-de-paris-domain-security
source_filename: eau-de-paris-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: eaudeparis.fr\n  https: false\ndomains:\n- domain: eaudeparis.fr\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/eau-de-paris/security/eau-de-paris-domain-security.yml
summary_line: DMARC
tags:
- Company
- Water Utility
- Public Sector
- Open Data
- Geospatial
- OGC
- France
- Paris
---
