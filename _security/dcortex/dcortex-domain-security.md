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
  domain: dcortex.ai
  spf: false
hosts:
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: dcortex.ai
  hsts: false
  https: true
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: dCortex Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for dCortex, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: dCortex
provider_slug: dcortex
slug: dcortex-domain-security
source_filename: dcortex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dcortex.ai\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: dcortex.ai\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-15'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dcortex/security/dcortex-domain-security.yml
summary_line: TLSv1.2 · DMARC
tags:
- Company
- Airlines
- Aviation
- Artificial Intelligence
- Operations
- Disruption Management
- Crew Scheduling
---
