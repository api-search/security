---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-30'
    published: false
  dnssec: false
  domain: carleton.ca
  spf: true
hosts:
- host: geomatics.carleton.ca
  https: false
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Geomatics & Cartographic Research Centre, Carleton University Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Geomatics & Cartographic Research Centre, Carleton University, probed live across 1 host(s) and 1 registrable domain(s). Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Geomatics & Cartographic Research Centre, Carleton University
provider_slug: geomatics-cartographic-research-centre-carleton-university
slug: geomatics-cartographic-research-centre-carleton-university-domain-security
source_filename: geomatics-cartographic-research-centre-carleton-university-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: geomatics.carleton.ca\n  https: false\ndomains:\n- domain: carleton.ca\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-30'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/geomatics-cartographic-research-centre-carleton-university/security/geomatics-cartographic-research-centre-carleton-university-domain-security.yml
summary_line: DMARC
tags:
- Company
---
