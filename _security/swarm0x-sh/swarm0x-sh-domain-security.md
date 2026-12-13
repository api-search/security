---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: swarm0x.sh
  spf: false
hosts:
- cert_expires: Feb 15 15:24:56 2027 GMT
  host: swarm0x.sh
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Swarm0x Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swarm0x, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Swarm0x
provider_slug: swarm0x-sh
slug: swarm0x-sh-domain-security
source_filename: swarm0x-sh-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: swarm0x.sh\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 15:24:56 2027 GMT\n  hsts: false\ndomains:\n- domain: swarm0x.sh\n  dnssec: false\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swarm0x-sh/security/swarm0x-sh-domain-security.yml
summary_line: TLSv1.3
tags:
- Blockchain
- CLI
- Monitoring
- Alerts
- Open Source
---
