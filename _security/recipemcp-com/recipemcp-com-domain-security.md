---
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-22'
    published: false
  dnssec: false
  domain: recipemcp.com
  spf: true
hosts:
- cert_expires: Dec 30 09:35:08 2026 GMT
  host: recipemcp.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Contact Center AI Operations Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Contact Center AI Operations, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Contact Center AI Operations
provider_slug: recipemcp-com
slug: recipemcp-com-domain-security
source_filename: recipemcp-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: recipemcp.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Dec 30 09:35:08 2026 GMT\n  hsts: false\ndomains:\n- domain: recipemcp.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-22'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/recipemcp-com/security/recipemcp-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Contact Center
- Artificial Intelligence
- Software Selection
- Research
- Guides
---
