---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-28'
    published: false
  dnssec: false
  domain: wiggle.network
  spf: true
hosts:
- cert_expires: Feb 14 09:00:46 2027 GMT
  host: wiggle.network
  hsts: null
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Wiggle Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Wiggle, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Wiggle
provider_slug: wiggle-network
slug: wiggle-network-domain-security
source_filename: wiggle-network-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wiggle.network\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 09:00:46 2027 GMT\n  hsts: null\ndomains:\n- domain: wiggle.network\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wiggle-network/security/wiggle-network-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Coordination
- Agents
- Messaging
- Privacy
---
