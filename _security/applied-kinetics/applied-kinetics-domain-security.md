---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-09'
    published: false
  dnssec: true
  domain: appliedkinetics.ai
  spf: true
hosts:
- cert_expires: Feb 10 23:29:49 2027 GMT
  host: appliedkinetics.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Applied Kinetics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Applied Kinetics, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Applied Kinetics
provider_slug: applied-kinetics
slug: applied-kinetics-domain-security
source_filename: applied-kinetics-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appliedkinetics.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:29:49 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: appliedkinetics.ai\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-09'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/applied-kinetics/security/applied-kinetics-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Data Center
- Energy
- Manufacturing
- Industrial
- Electrical Equipment
- Cooling
---
