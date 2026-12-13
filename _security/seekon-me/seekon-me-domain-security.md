---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: seekon.me
  spf: false
hosts:
- cert_expires: Jan 19 03:36:49 2027 GMT
  host: seekon.me
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: SeekOnMe Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SeekOnMe, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: SeekOnMe
provider_slug: seekon-me
slug: seekon-me-domain-security
source_filename: seekon-me-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seekon.me\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 03:36:49 2027 GMT\n  hsts: false\ndomains:\n- domain: seekon.me\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seekon-me/security/seekon-me-domain-security.yml
summary_line: TLSv1.3
tags:
- Artificial Intelligence
- Commerce
- Product Data
- Catalog
- AI Agents
---
