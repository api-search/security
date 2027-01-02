---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: mindrank.ai
  spf: true
hosts:
- cert_expires: Jan 24 07:37:14 2027 GMT
  host: www.mindrank.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MindRank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MindRank, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MindRank
provider_slug: mindrankai
slug: mindrankai-domain-security
source_filename: mindrankai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mindrank.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 07:37:14 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mindrank.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mindrankai/security/mindrankai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Drug Discovery
- Biopharma
- Small Molecule
- Peptide Therapeutics
- Antibody Therapeutics
- RNA Therapeutics
- Clinical Research
---
