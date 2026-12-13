---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wimberly.solutions
  spf: true
hosts:
- cert_expires: Feb  5 00:33:27 2027 GMT
  host: wimberly.solutions
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wimberly Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wimberly Solutions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Wimberly Solutions
provider_slug: wimberly-solutions
slug: wimberly-solutions-domain-security
source_filename: wimberly-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wimberly.solutions\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 00:33:27 2027 GMT\n  hsts: false\ndomains:\n- domain: wimberly.solutions\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wimberly-solutions/security/wimberly-solutions-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Compliance
- Data
- Sanctions
- Ohio
---
