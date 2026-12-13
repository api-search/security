---
description: ''
domains:
- caa: []
  dmarc: false
  dns_aid:
    agents: []
    checked: '2026-11-22'
    index:
    - alpn:
      - h2
      target: remote.observer
    published: true
  dnssec: true
  domain: remote.observer
  spf: false
hosts:
- cert_expires: Feb 17 20:57:18 2027 GMT
  host: remote.observer
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Remote Observer Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Remote Observer, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Remote Observer
provider_slug: remote-observer
slug: remote-observer-domain-security
source_filename: remote-observer-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: remote.observer\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 20:57:18 2027 GMT\n  hsts: false\ndomains:\n- domain: remote.observer\n  dnssec: true\n  caa: []\n  spf: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-11-22'\n    published: true\n    index:\n    - target: remote.observer\n      alpn:\n      - h2\n    agents: []\n"
source_yaml_url: https://artifacts.apis.io/remote-observer/security/remote-observer-domain-security.yml
summary_line: TLSv1.3 · DNSSEC
tags:
- Company
- Telemetry
- Artificial Intelligence
- Blockchain
- USDC
- Solana
---
